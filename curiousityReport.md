# Curiosity Report: AWS DynamoDB

## Why choose this topic?

Throughout my Computer Science courses, I have built a handful of projects that
require persistent storage. I became familiar with running MySQL locally and
experienced running end-to-end tests on my tables. However, last semester I got
my first introduction to Cloud Databases through using MongoDB. Since QA wasn't
the focus at the time, I ran limited tests, most of which were not written by
me, and the choices were not up to me but instead guided by the instruction. So,
when I had to start testing a project this semester that uses DynamoDB, I became
very frustrated with the tedium of it all: orphaned test data, manual cleanup,
and test users that, if shared among a QA team would create a security risk
sitting among the tables of real users. I came up with a wealth of questions:
Why cloud databases? Why DynamoDB? Is there a better way to test this? That is
what I set out to answer for this report.

## Why Cloud Databases?

I conducted some preliminary research on cloud databases and whittled down my
question to be more specific: What are the major differences between managed and
self-hosted (self-managed) databases? Cloud Databases are often conflated with
being exclusively managed (meaning managed by a third party) but the distinction
is important since there are third party alternatives as well as personal
solutions to all kinds of storage.

As stated in the article
[_What are Managed vs Self-Managed Databases? Choosing the Right Database Management Approach_](https://www.digitalocean.com/resources/articles/managed-vs-self-managed-databases)
by DigitalOcean, "A managed database is a cloud-based database solution provided
by a cloud service provider." The article went on to explain many positives of
this approach, which boiled down to reliable scalability and reduced technical
burden. This is a huge win for the DevOps team! That means fewer sleepless
nights worrying about your onsite server catching on fire or that you may have
experienced a sudden influx of traffic that shoots latency through the roof for
days or even weeks as you struggle to upgrade the system. The biggest drawback
is the loss of control and compounding costs of operations. This is why many
professors start their students with self-hosted, local instances using MySQL:
it's free and it's entirely manual.

Choosing a database solution is a constant weighing of these two sides. Some try
to bridge the gap with a Goldilocks solution, like
[SelfHost.dev](https://selfhost.dev/blog/managed-vs-self-hosted-database-5-reasons/),
which promises their consumers keep control, flexibility, and visibility without
suffering operational overhead, infrastructure complexity, or constant
maintenance burden. Other leading contenders in Cloud Database solutions include
Amazon RDS, Microsoft Azure SQL Database, and Google Cloud SQL
([TechRadar](https://www.techradar.com/best/best-cloud-databases)) and I could
do an in depth dive on each, but today we will be looking at DynamoDB
specifically.

## Why DynamoDB?

According to the [AWS page on DynamoDB](https://aws.amazon.com/dynamodb/), there
are five benefits of DynamoDB: its serverless structure, its reliable
performance at scale, its high application resilience, its optimized costs, and
its interoperability across AWS. All five are relevant reasons to choose
DynamoDB, but the three that stick out to me are the structure, the cost, and
that AWS familiarity. As a serverless database, there's a major decrease in
operations which contribute directly to that low cost. You can pay only for what
you need, even if that number is zero, which is perfect for a college student
with revolving and unfinished projects. Furthermore, as a student I am already
familiar with many other AWS tools, so I naturally gravitate to learning other
AWS solutions just to keep everything operating in one place. What may seem like
irrelevant preference is actually a huge factor in reducing cost, necessary
training, and overall tedium!

## Is there a better way to test?

This is where we must answer the final question of how to test using DynamoDB.
In this specific circumstance, what are the 'state of the art' options for
testing DynamoDB tables? Well, we have the first way I used for my other
project: testing against real tables. This means full integration tests that
actually add items to the tables held in DynamoDB. The best reason to do this,
even if it requires cleanup, is that you know the system truly works, including
any other AWS managed tools like IAM roles and Lambda functions, just like my
other project uses. Another approach would be mocking the AWS SDK. Mocking is
the fastest way to check that your code works, but it doesn't test DynamoDB
behavior, just the expected behavior of your code. Finally, you can use an
emulator to run the tables locally, like DynamoDB Local, or LocalStack. Since
this doesn't touch the real tables, this means no cleanup, but it also means
that credentials aren't checked during testing, so permission mistakes won't
show up until production. That is why I chose to add a quick demonstration using
fake credentials while trying to list the real tables in the experiments below.

## Experiments

### Setup

**Prerequisites:** Docker Desktop (running), Node.js (I used v24), and the AWS
CLI.

1. Start DynamoDB Local in Docker (command from the
   [DynamoDB Local setup guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html)):

```bash
docker run -d -p 8000:8000 --name dynamodb-local amazon/dynamodb-local
docker ps
```

2. Create a Node project and install the AWS SDK and Jest:

```bash
mkdir CuriosityReport && cd CuriosityReport
npm init -y
npm install @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
npm install --save-dev jest
```

3. Create `userDao.js`. The `DYNAMO_ENDPOINT` environment variable decides
   whether the code talks to DynamoDB Local or to real AWS; the rest of the code
   is identical either way.

```js
const {
    DynamoDBClient,
    CreateTableCommand,
    DeleteTableCommand
} = require('@aws-sdk/client-dynamodb');
const {
    DynamoDBDocumentClient,
    PutCommand,
    GetCommand
} = require('@aws-sdk/lib-dynamodb');

// If DYNAMO_ENDPOINT is set (e.g. http://localhost:8000), talk to DynamoDB Local.
// Otherwise, this same code would talk to real AWS.
const localEndpoint = process.env.DYNAMO_ENDPOINT;

const client = new DynamoDBClient({
    region: 'us-east-1',
    ...(localEndpoint && {
        endpoint: localEndpoint,
        credentials: { accessKeyId: 'fake', secretAccessKey: 'fake' }
    })
});
const doc = DynamoDBDocumentClient.from(client);

async function createUsersTable(tableName) {
    await client.send(
        new CreateTableCommand({
            TableName: tableName,
            AttributeDefinitions: [
                { AttributeName: 'alias', AttributeType: 'S' }
            ],
            KeySchema: [{ AttributeName: 'alias', KeyType: 'HASH' }],
            BillingMode: 'PAY_PER_REQUEST'
        })
    );
}

async function deleteTable(tableName) {
    await client.send(new DeleteTableCommand({ TableName: tableName }));
}

async function putUser(tableName, user) {
    await doc.send(new PutCommand({ TableName: tableName, Item: user }));
}

async function getUser(tableName, alias) {
    const result = await doc.send(
        new GetCommand({ TableName: tableName, Key: { alias } })
    );
    return result.Item;
}

module.exports = { client, createUsersTable, deleteTable, putUser, getUser };
```

### Experiment 1: Can tests clean up after themselves?

**Goal:** Run tests against DynamoDB that create their own throwaway table and
delete it afterward, without touching my real AWS tables.

1. Create `userDao.test.js`:

```js
const {
    createUsersTable,
    deleteTable,
    putUser,
    getUser
} = require('./userDao');

// A unique table name each run, so tests never collide with old data
const TABLE = `users-test-${Date.now()}`;

beforeAll(async () => {
    await createUsersTable(TABLE);
});

afterAll(async () => {
    await deleteTable(TABLE);
});

test('can save and read back a user', async () => {
    await putUser(TABLE, {
        alias: '@testuser',
        firstName: 'Test',
        lastName: 'User'
    });
    const user = await getUser(TABLE, '@testuser');
    expect(user.firstName).toBe('Test');
});

test('missing user returns undefined', async () => {
    const user = await getUser(TABLE, '@nobody');
    expect(user).toBeUndefined();
});
```

2. In `package.json`, set the test script so Jest points at DynamoDB Local:

```json
"test": "DYNAMO_ENDPOINT=http://localhost:8000 jest"
```

3. Run the tests:

```bash
npm test
```

```
 PASS  ./userDao.test.js
  ✓ can save and read back a user (44 ms)
  ✓ missing user returns undefined (4 ms)

Test Suites: 1 passed, 1 total
Tests:       2 passed, 2 total
Snapshots:   0 total
Time:        0.633 s
```

4. Check that no tables were left behind in DynamoDB Local, and that nothing was
   added to my real AWS account:

```bash
aws dynamodb list-tables --endpoint-url http://localhost:8000
```

```json
{
    "TableNames": []
}
```

```bash
aws dynamodb list-tables --region us-east-1
```

```json
{
    "TableNames": ["authtoken", "feed", "follows", "story", "user"]
}
```

(The second list is only the real tables from my other project; no test tables.)

**Result:** As is shown in the result, the tests don't actually touch any real
tables on DynamoDB and the temporary table is cleaned up locally. This is
exactly the kind of testing that would remedy my original frustration, as it
tests my code against the DynamoDB structure without leaving behind data I have
to clean up manually on the web service side. The only limitation is that the
permissions are not checked, which is demonstrated more clearly in Experiment 2
below. I will take that trade off, though, as it will take far less tedium to
check the permissions accuracy than to clean up behind every testing suite run.

### Experiment 2: Does DynamoDB Local check credentials?

**Goal:** Based on the
[DynamoDB Local usage notes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.UsageNotes.html),
check whether DynamoDB Local validates AWS credentials the way real DynamoDB
does.

1. Send a request with fake credentials to DynamoDB Local:

```bash
AWS_ACCESS_KEY_ID=fake AWS_SECRET_ACCESS_KEY=fake aws dynamodb list-tables --endpoint-url http://localhost:8000 --region us-east-1
```

```json
{
    "TableNames": []
}
```

2. Send the same request with the same fake credentials to real AWS:

```bash
AWS_ACCESS_KEY_ID=fake AWS_SECRET_ACCESS_KEY=fake aws dynamodb list-tables --region us-east-1
```

```
aws: [ERROR]: An error occurred (UnrecognizedClientException) when calling the ListTables operation: The security token included in the request is invalid.
```

**Result:** From this output we can see that DynamoDB Local accepted the fake
keys, whereas the real AWS rejected them. This can hide some errors that won't
show up in local testing and will mean some double checking of managing roles
and credentials. That can get especially difficult in a job with high turnover
and constantly changing roles to manage security, but as I stated before I will
take the operative cost of managing roles over manual test cleanup.

## What did I learn?

The research process for this paper began so disjointedly that not ever effort
made it directly into this report. For a while, I wasn't even certain what my
actual question was. But, once I landed on my actual question being "managed vs
self-hosted" it got a lot easier to research relevant topics. Honestly, there
are so many more rabbit holes I could have slipped down, but what I did learn
turned out to be quite immediately relevant to not only the project from my
other class, but personal projects I am working on right now. In the end, I
learned that the wide world of DevOps and QA is so large that the more I learn
the less I know; I keep uncovering new patches of turned soil that I can never
hope to find all the buried treasure. At least, the world of Databases seems a
little less overwhelming to me now, and I understand there is a trade-off to
everything. If I remain curious, though, I can take each development in stride
instead of under foot.

## References

- DigitalOcean.
  [What are Managed vs Self-Managed Databases? Choosing the Right Database Management Approach](https://www.digitalocean.com/resources/articles/managed-vs-self-managed-databases)
- SelfHost.dev.
  [Managed vs Self-Hosted Database: 5 Reasons](https://selfhost.dev/blog/managed-vs-self-hosted-database-5-reasons/)
- TechRadar.
  [Best Cloud Databases](https://www.techradar.com/best/best-cloud-databases)
- Amazon Web Services. [Amazon DynamoDB](https://aws.amazon.com/dynamodb/)
- Amazon Web Services.
  [Deploying DynamoDB Local on your computer](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html)
- Amazon Web Services.
  [DynamoDB Local usage notes](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.UsageNotes.html)
