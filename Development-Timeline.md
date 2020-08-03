All dates are **tentative** (except, the launch date will have to be before September 14th)

# Pre-Beta

**Start: July 30, 2020**

The first and most chaotic of the stages. The pipeline for this stage will be as follows:

* Pushing everything to `alpha`

Plain and simple. Since I'm the only developer, why not.

# Beta

**Start (deadline for MVP 1): August 17, 2020**

For the beta stage, the initial push will be contingent on the product's ability to be a **Minimum Viable Product (MVP)**. This means living up to the specifications of "MVP 1" mentioned in the docs.

Following the completion of MVP 1 (the start of Beta phase), several other MVPs will be made (MVP 2, MVP 3, etc). These MVPs will iteratively build on each previous, and will each come with several rounds of user feedback implemented.

Pipeline for beta stage:

* All changes pushed to alpha. Any substantial features being worked on should come as feature branches and PRd to alpha (unless it's only Jared - then it doesn't matter too much). At this point in time, the alpha version will potentially be available for TestFlight, although this might be improbable due to the sheer speed alpha is updated.
* When a notable feature batch is in alpha, a PR will be merged to `beta` branch. This code will then be immediately packaged and uploaded to TestFlight + Android whatever for testing.

Pipeline for MVPs:

* Starting out with MVP 1 (initial beta release), we will push iterative development on multiple other "Minimum Viable Products". Each MVP will build off of the previous, and will contain a **considerable amount** of user feedback per round. Each MVP will be focused on **user experience + usability**.
* For MVPs, we will have a group of testers under the MVP group on TestFlight/Android testing. We will send out a feedback form upon upload of each MVP version, and get back a completed survey from each of the testers regarding usability. All of these comments will be regarded and thrown into the pipeline in preparation for the next MVP.

This might be a bit confusing - let's look at a sample pipeline with alpha, beta, and MVP versions:

```
0.0.1 alpha build 1
0.0.1 alpha build 2
...
0.1.0 beta - MVP 1 (build 15)
0.1.0 alpha build 16
0.1.0 alpha build 17
...
0.1.1 beta build 25
0.1.1 alpha build 26
...
0.3.0 beta with lots of feedback - MVP 2 (build whatever)
...
```

As you can see, not all beta versions have to be MVPs. We only want like 2-4 MVPs in total - these are meant to be fully-functional versions of the app that we disperse to our set group of testers.

# Launch

Post-launch, the process will be even further stringified:

* All changes pushed to alpha or feature branches and PRd into alpha
* Feature batches PRd and merged to beta
* Major app versions PRd and merged to `master` branch

Because we're not actually running the app off GitHub with CI/CD, we can push broken code to master! Well, we really shouldn't, but it's not the end of the world if we do...