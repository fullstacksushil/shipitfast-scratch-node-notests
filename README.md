# shipitfast-scratch-node-notests

A test target for shipitfast's Readiness check. It is the same minimal Node
project as `shipitfast-scratch-node`, with a lockfile and the Postgres in
`docker-compose.test.yml`, but with no tests and no `test` script. It has no
`.shipitfast/policy.yml`: the Node detection row resolves its Environment, and
its test command exits 5 ("package.json has no test script"). Expected result:
`bootstrap`.
