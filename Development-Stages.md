# Pre-Beta

The first and most chaotic of the stages. The pipeline for this stage will be as follows:

* Pushing everything to `alpha`

Plain and simple. Since I'm the only developer, why not.

# Beta

For the beta stage, the initial push will be contingent on the product's ability to be a **Minimum Viable Product (MVP)**. This means living up to the specifications of "MVP" mentioned in the docs.

Pipeline for beta stage:

* All changes pushed to alpha. Any substantial features being worked on should come as feature branches and PRd to alpha (unless it's only Jared - then it doesn't matter too much). At this point in time, the alpha version will potentially be available for TestFlight, although this might be improbable due to the sheer speed alpha is updated.
* When a notable feature batch is in alpha, a PR will be merged to `beta` branch. This code will then be immediately packaged and uploaded to TestFlight + Android whatever for testing.

# Launch

Post-launch, the process will be even further stringified:

* All changes pushed to alpha or feature branches and PRd into alpha
* Feature batches PRd and merged to beta
* Major app versions PRd and merged to `master` branch

Because we're not actually running the app off GitHub with CI/CD, we can push broken code to master! Well, we really shouldn't, but it's not the end of the world if we do...