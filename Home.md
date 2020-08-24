Welcome to the slurpy-client wiki!

This is the very beginning of our journey and we hope you'll enjoy it as well as we do.
Slurpy is a little python flask based http service that lets you create random inboxes and receive emails. It lets us avoid a problem of sorting our inbox in order to find exact email we need - when you got only one email you dont need any type of search algorithms.
It helps us in our test automation cases to check if our (job-wide) service properly sends emails, but there are a lot of cases we do want to you to help us to explore - thats how we can improve our little Slurpy step by step.

As for tech speech slurpy is as simple as it could be - when you perform any kind of request (except asking how's job doing) it puts that to an async queue so our service wont freeze and return you a jobId so you can poll job state by yourself.