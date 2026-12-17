## Ways to ship more code:
- have lots of e2e test because they tell if the feature is working correctly
- give claude a way to do the smoke testing (e2e manual testing), you can use chrome dev tools mcp for web development or and ios/android mcp for mobile apps
- failing tests require human attention if Claude cannot fix it after 3 rounds
- commits gets stamped on how they were tested, including none where the code wasn't covered by testing and a why
- the code reviewer agents get reviewed to see how many changes were reversed and if they are legit blocking of changes
- set up evaluations based on previous failures
- flaky tests if they cannot be fixed get deleted and then it writes down why the delete happened
- human attention is a scarce resource due to our biology and it cannot be replenished in the same time, rest is necessary
- a develope can implement the task E2E just by himself without requiring external reviewers, this has been proven to work for Anthropic
- review and addressing the items found through agent review are dealt with before a human looks at the change to reduce back and forth between the dev and the agent
- humans still play an important role in the whole process, contrary to the idea that AI does all the job now, human intuition is hard to be replaced. For instance AI due to probabilty calculations could decide that deleting the db and recreating it is the best way to fix the problem (see Amazon incident from a while ago) while even a junior would know that is not an acceptable solution
- pipeline re-runs on develop so merged PRs don't break develop
- ability to rollback quickly because some bad PRs get

## Diagrams
![Multiple layers of code review](images/layers.png)

![The pipeline/gates a PR has to go through](images/life_of_a_change.png)

![The levels of human review](images/lvlsOfHumanReview.png)

Sources: <br>
https://claude.dev/blog/solving-code-review-at-anthropic/ <br>
https://claude.dev/blog/solving-code-review-at-anthropic/