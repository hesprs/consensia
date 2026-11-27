---
version: 0.1
---

# Consensia: a high-performance blockchain architecture with asynchronous execution

## "Client-Server" Split

Traditional Web2 infrastructure uses the client-server topology to ensure internal consistency and high throughput. Consensia implements the decentralized variant.

The cluster, is the Consensia equivalence of "nodes" in the Ethereum-style blockchain sense. It is a persistent, append-only data log additionally does the following smart jobs:

1. handles CNS transaction
2. identifies valid verified end transactions and apply their diffs
3. collects gas fee for each transaction

It do not execute any ASC or need any VM. Internally between cluster nodes, they interconnect and performs consensus and block proposal. This is the blockchain part of Consensia.

The citizens, can be any of the Consensia users, are the true executor and attestor of smart contracts and the cluster consumes their approved diffs. They can post arbitrary messages to the cluster, and the message will be propagated to the chain. A message's content is not constraint, messages matching specific schemas are called transactions.

Both the cluster members and the citizens need a score to discriminate their voting power, they share the single PoE score dataset stored in the chain.

## Asynchronous Smart Contract (ASC)

Smart contracts are historically synchronous. In Ethereum, all smart contracts must be executed one by another in rigid order, and block the proposal of blocks. This harms blockchain's throughput catastrophically and makes the gas fee scale linearly with the computation used to execute a smart contract.

In consensia, the only form of smart contract is ASC. An ASC can be executed at anytime, by any party, often off-chain, and can take hours to days to complete. They are initiated by blocks, but are not bounded to them. This is how TLSNotary, complex statistical transformations, DAG workflows, and even AI inference are made possible in a blockchain. With ASC, the chain of transaction proposal is able to move beyond transaction execution.

### Construction

Topologically, an ASC is composed by a starting transaction, and an arbitrary number of process transactions which must contain an ending transaction, declared at transaction posting time. To invoke a smart contract, the starting transaction is firstly submitted, then anyone can submit process transactions in later blocks.

The ending transaction carries important weight of verifying the validity of the entire ASC instance execution and allocate the execution fee proportionally for each party involved. It can produce trinary results: `verified` with diff to apply to the blockchain state, `failed` meaning that the execution should be terminated with no valid result, and `pending` meaning that there's no result, but the ASC should not be terminated. Each ending transaction needs to be voted by the citizens with `attest` transactions, until the approval reaches a scale to be applied by the cluster. The first ending transaction that is approved is seen as the end of an ASC execution, with its diff applied to the blockchain state.

Similar to Solana, each ASC invocation must declare the accounts it would mutate, mutation outside those accounts will be `failed`. When a ASC ends with approved `verified`, the state mutation will be applied at the block height of the start block, so later invocations mutating the same account must wait for the prior ones to finish.

ASC authoring is very different from Ethereum-style smart contract authoring, more like a static class with methods and a start hook, their's no state in the class and each state must be obtained either from chain state or the existing transactions posted in the ASC execution. Each method can produce a return value and/or post a process transaction at the end; and there must be one "ending" method who posts the ending transaction, and whose return value stands for the return of the ASC when called by external ASCs. The simplest ASC is a single start hook executing the ending method, which maps directly to the simple EVM-smart-contract style execution. More complex ASCs would involve non-ending process transactions. Any message can be posted to belong to an executing ASC instance, so the methods must validate those transactions before using them.

### Calling Others

ASC also supports calling other ASCs within it, via two major ways:

1. The parent ASC instantiates the child ASC in-context, and executor executes itself and calls its methods directly.
2. The parent ASC posts a process transaction that is also the starting transaction of the ASC being called, and wait for the ASC to resolve. The ASC cost is afforded by the executor itself. The parent ASC's incentive design decides whether to compensate this cost or not.

### Race Condition

Citizens interact with the chain through the cluster; the cluster processes transactions and proposes blocks fast; while network latency can grow to hundreds of milliseconds between a cluster node and a citizen. It is very common that in the same ASC execution, two citizens post identical ending transaction or the same external contract calls at the same time, resulting to duplicated messages. This is resolved at block proposal time within the cluster: in the same parent ASC instance, identical ending transactions are seen as the later citizen attests the first, and identical ASC call transactions are ignored.

### Good Practices

To author a good ASC, the verifiability requirements still apply: all executors must either generate a verifiable proof (ZK proof / TLSNotary), or commit the result into a "observatorium" and let it undergo days to weeks of game-theoretic whistleblowing from any of the blockchain members. For deterministic execution, any non-deterministic execution such as fetching from internet should not lead to an ending transaction directly, which would cause non-deterministic state mutation. In this scenario the fetching result should be put within a process transaction, and the ending transaction verifies its TLSNotary instead. All mechanisms stated in this paragraph belong to contract implementation, which is not the business of Consensia citizen or cluster software.

For simple ASCs, the invocator can self-execute the transaction and post the start transaction, some process transactions, and the ending transaction in the same batch, so the citizens only need to verify the validity of the ending logic to get the ASC approved.

## CNS Transaction

CNS is the native coin of Consensia, whose transactions are directly handled by the cluster synchronously. The logic and storage are baked into the cluster node code instead of in any ASC.

Each transaction, including those transacting CNS, posted to the cluster have a very trivial but non-zero gas fee based on the transaction body size. The gas fee is automatically decreased from the transaction invoker's account and the ones with insufficient balance are rejected by cluster nodes directly.

The execution fee of ASC are billed separately. In the simplest abstraction, each ASC starting transaction declares a fee meaning the CNS the invoker is willing tto pay for this execution. The cluster identifies ASC starting transactions and tries to subtract the declared amount from the invoker's account. The ones with insufficient balance are also rejected before it is accommodated in a block.

In the auction pool of the ASCs that are posted and not finished, rational consensia citizens choose the one with the highest return to execute and post results for. When the instance has been terminated, either succeeded or failed, the contract allocates the execution fee to parties using percentages. The execution fee of a failed ASC execution is forfeited and still allocated according to the involved parties.

An ASC invoker can post a special process transaction to a running ASC that allows them to add more CNS reward to it. An ASC execution cannot be cancelled once posted.

## TLSNotary Replacing Oracles

Blockchains have historically used "oracles", i.e., several selected information services that feeds "authoritative" real-world data onto the chain. But this creates the problem of centralization: if only one or several parties can feed the data, then the security of the entire chain is dependent on the honesty of those oracles. Under the hood, oracles might fetch data from the same real-world institution, which backfires the purpose of diversification.

TLSNotary is an open-source protocol that lets an actor prove that a server sent you particular data over HTTPS, without revealing the whole session, credentials, or other private information.

This is the simple and complete replacement of oracles, and transforms opaque and complex oracle mechanisms into TLS sessions. By fetching the resource from multiple servers, the diversification improves linearly and transparently; when one data source produces malformed response, the data from other sources compensates.

## Proof of Evaluation

Instead of locking into a single consensus scoring mechanism like PoS and PoW, Proof of Evaluation is an extensible registry of scoring protocols composed into consensus weight; each protocol is also a simple ASC that produces a final score for the target.

An ASC protocol can replicate many consensus mechanisms easily, like PoS that the invoker transfers a stake to the contract and then it issues a score for the invoker, or Proof of Compute that calculates the total value of ASCs whose ending transaction is firstly proposed by the target and get verified.

The PoE score dataset is the state of the scoring ASC stored in the chain, snapshotted regularly each epoch. The active dataset is the latest snapshot.

### Motivation

Every blockchain consensus mechanism is ultimately answering: "What prevents someone from pretending to be many?"

PoW achieves this via thermodynamics but introduced waste, PoS via economics but introduced plutocracy, but there are much more things that inhibit scarcity. ASCs allowed many more operations to be carried out in a blockchain. And recent technological advancements, like Large Language Models (LLM) and System One Decision Models (make decisions in a single forward pass), enabled deterministic, fast, and accurate intelligence.

Our vision is that, as Consensia evolves, protocols measuring the real-world volunteer contributions can be involved in the consensus aggregation.

"Contribution" has been a subjective measure, but with ASCs, TLSNotary, and the exponentially advancing artificial intelligence technology, we are ever approaching the breakthrough.

Consensia will become a cosmopolitan digital public infrastructure that allows the every volunteer: open-source developers, public domain artists, and much more, to gain the reward and recognition they deserve. The security is not dependent on walled-gardens, the security of the chain increases on each one more protocol, more citizens, and more recognized volunteers. And ideally, the diversification of the chain would be comparable of the diversity of the human society; a single protocol might be easy to break, but it harms trivially to the chain as a whole and self-heals. All protocols and all contributions cannot break all at the same time, if they do, the human society would also no longer exist.
