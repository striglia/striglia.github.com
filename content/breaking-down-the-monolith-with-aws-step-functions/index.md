---
title: "Breaking down the monolith with AWS Step Functions"
type: page
description: "How Yelp moved subscription billing from a nightly batch to a workflow for each account."
showPublishDate: false
---

*Author’s version of the [Yelp Engineering article](https://engineeringblog.yelp.com/2017/11/breaking-down-the-monolith-with-aws-step-functions.html) from November 2017. This text edition omits the original screenshots and diagrams. [Watch the re:Invent presentation](/talks/#reinvent) for a walkthrough.*

Yelp Engineering has been working hard on breaking down our largest monolithic code base (yelp-main) for the past few years. We’ve made great progress, but some of our oldest, most critical code remains within yelp-main. A great example of an older system is our monthly subscription billing cycle, which is core to how Yelp makes revenue.

The Revenue engineering team knows these old systems should be moved into services, but the challenge of extracting old, tangled, business critical code has proven too expensive and dangerous so far. Luckily a new framework was announced by AWS at the end of 2016 - Step Functions, or SFN for short. This post covers how we’re leveraging SFN to achieve escape velocity from yelp-main, represent our business processes better, and build a more reliable, observable system along the way.

## A subscription billing primer

The subscription billing process lies at the center of a large nightly chain of batches. This pipeline takes hours to run each night and its ownership spans several teams at Yelp. Subscription billing consists of three conceptual jobs in the center of this pipeline:

1. billing accounts (how much does each account owe?)
1. invoicing (rolling up these line items into a single bill)
1. collections (actually collecting payment for the invoices)

Each of these three steps runs over all relevant payment accounts before the next step proceeds. This fact has a few implications for the stability and performance of these jobs:

- We are billing for more than 100k accounts, so each of these steps is doing significant work and takes hours to run in the best case
- Making sure these steps complete cleanly and correctly is incredibly important! These steps operate over all accounts at once and one broken or slow account can block the entire rest of the pipeline.

As the number of advertisers at Yelp has grown, it has been a challenge to keep this process scaling successfully. We’ve had to introduce concurrency frameworks into our batch processing libraries, been very conservative when changing the code, and generally spend a ton of time just maintaining the status quo.

A few key limitations have kept us from moving this code into services:

- These processes did not have clear APIs in our monolith. They were invoked by the daily billing pipeline and ran over all accounts in semi-parallel fashion.
- The data backing these various processing steps is entrenched in yelp-main. Moving the backing data out felt impossibly expensive, but if the data was left in yelp-main it wasn’t clear what value a service would provide.
- Some steps -- like marking invoices as paid -- currently leverage very stringent ACID guarantees (via MySQL transactions) to ensure our ledgers are consistent with payments we’ve collected from advertisers. Moving to a service would require devising an alternative way to maintain the same consistency guarantees.

These collective challenges had successfully prevented any significant servicification of subscription billing. We saw no cost-effective way for a small team to extract a service without unacceptable consequences. Luckily for us, a solution was right around the corner.

## SFN steps into the breach

AWS Step Functions released to the public in December 2016, offering workflow coordination using state machines. It implements basic primitives for you, including retries, branching, and timeouts. SFN delegates to your own code (called “activities”) for more complex side effects, like writing to a database, or calling an internal service.

The flexibility of SFN’s state machine language allows it to apply to a variety of use cases, but the core appeal for us came down to a few important features:

- There are few limitations on how long an activity can run. If you aren’t ready to break up your code into bite-sized activities, you can run very large ones in the meantime.
- SFN activities are code-base agnostic. This means your workflow can coordinate activities that live across services seamlessly.
- Retries and timeouts allow you to flexibly ensure individual activities are robust and complete successfully.
- Executions can be run in parallel at significant scale. SFN can run up to a maximum of 1 million executions at once.

SFN has a lot of potential as a framework which can support old, monolithic code that wants to act in a service-like way. It seemed like a great match for our workflow-like process for subscription billing, so we launched into an initial project to integrate it.

## Our first pass - bookkeeping on SFN

Subscription billing had three fundamental steps: bookkeeping, invoicing, and collections. For our first stab at this project, we decided to tackle moving the first step of this process behind an SFN workflow. This offered a relatively well-scoped amount of work and let us work on the interface to this process without scoping in the task of moving invoicing and collections into SFN.

Our very first step was to decide the workflow’s interface. The old batch code roughly looked like:

```python
def runner(all_accounts):
    for chunk in all_accounts:
        dispatch_work(chunk)

def worker(chunk):
    for account in chunk:
        bill_account(account)
```

Our batch parallelism framework divided the set of all accounts into sections, and dispatched each chunk of accounts to a different worker process. We wanted to take advantage of the significant parallelism available in SFN, so we determined a single workflow should perform subscription billing for a single account. To avoid a regression from our legacy system’s end-to-end performance, we could simply fire off many of these workflows in parallel.

Once this was determined, we built an API for billing a single account. Luckily this was very nice and simple, just an account ID and a date for billing (in case we needed to re-run past workflows). Now note the beauty of this: we just made running subscription billing feel like talking to a service, even though we have yet to migrate the actual behavior out of our monolith. This isn’t quite as good as actual service migration, but it’s a big step in the right direction for very little effort!

And finally we need to implement our workflow’s state machine. We started by keeping it simple: just making one large activity to match our old monolithic functionality! We knew this probably wouldn’t stay this way forever, but it made migration incredibly straightforward and let us get a baseline implementation for our SFN workflow quickly and easily.

## Polishing for observability and performance

We tested this in production and saw the pieces working together just as intended. We kept a careful eye on two historic pain points for subscription billing — making sure any issues in the pipeline were highly visible to on call engineers, and that the pipeline stayed highly performant.

If there were any transient issues billing an account, the retries we built into our workflow would simply re-run the bill_account activity. If an account had fundamental issues that caused billing to fail repeatedly, we’d eventually exhaust our retries or timeouts and the whole execution would be marked as failed in SFN. This execution failure was so important for us, that we added an explicit state in the workflow to represent success and failure. These activities were solely there to push that success/failure fact into Yelp monitoring systems (like SignalFX) along with some identifying information like account ID and SFN execution ARN.

This set-up ensures that we aren’t bothered by one-off flakes that are cleanly handled by retries, but we’ll stay aware of any issues that cause entire accounts to fail to be billed. That increased awareness also means we can continue billing other accounts in parallel while our on-call engineers are notified and handle the individual broken accounts — no more blocking the whole pipeline for a single bad account!

We also saw wins from a performance perspective. SFN’s parallelism worked well, even outperforming our own previous parallelism by avoiding some previous limitations. We even further increased this advantage by revisiting our workflow design and breaking bill_account into a few parallel steps for different types of subscription products. It was the work of a couple hours to design a new workflow where these steps were done in parallel, and the associated changes to the activities were quite easy.

The result was a slightly faster billing process with nearly no extra engineering effort. SFN’s job as a highly-scalable coordinator of these complex workflows worked very nicely and our hypothesis that SFN workflows would be easy to refactor down the line was proven out.

## Results and future plans

So after all that effort, what did we end up with? We have installed this new subscription billing process alongside the old one and are rolling over all accounts to be processed by the SFN workflow. So far, we’ve found it to be very stable and capable of significant parallelism (after some adjustment of default API limits). We have gained a clear API to bill a single account, and the whole process is more resilient and observable than before.

Our next goal after this is to continue to incorporate the invoicing and collection steps into this workflow. Each of these is even more complicated internally, and we aim to simplify the number of dependent systems by leveraging the retries, timeouts, and parallelism built right into SFN. Look for us at re:Invent 2017, speaking in [breakout session CMP319](/talks/#reinvent) on this project alongside the Step Functions team.
