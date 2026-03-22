# Solving On-Chain Randomness on Solana Without External VRFs

**How I built a zero-cost, manipulation-resistant random number system using future blockhashes while working as a developer at ultimo.gg**

---

## Introduction

In my role as a developer at ultimo.gg, I had to develop an on-chain game engine for a game of Russian Roulette on the Solana blockchain. Five players enter the game, and four players get eliminated one by one over four rounds. The last player wins. All of this is done on chain through smart contracts(programs) on the Solana blockchain.

In a game where money is at stake, the randomness of which player is eliminated must be fair and unbiased. If any player could predict or influence the outcome, then the game is not fair and is essentially broken. Players must have trust in the system, and it would be nice if they could even verify it for themselves.

This is a simple problem, but fair randomness on a blockchain is one of the hardest problems in smart contract development. Solana has no random number generator. Every project using Solana must figure out how to get randomness on their own. And almost every solution is fundamentally flawed.

To make things worse, the game requires 4 different random results per game (one per round), and the games are played continuously. So, the solution must be cheap, fast, and tamper-proof.

In this case study, I will go through all the approaches I took to try to solve the problem, why they failed, and how I finally created a system to overcome all these issues with just the native Solana tools.

---

## The Problem

I was working on a game that had continuous games being played over the Solana blockchain. The game needs 4 different random results per game, one per round, and they're all back-to-back all day. I had to find a way to get randomness that was fair, cheap, fast, and not possible to manipulate.

On a standard server, getting a random number is easy. You can call a function, `Math.random()`, and voila, you get a random number. No one else needs to agree to what that number is. On a blockchain, however, all validator nodes on the network must execute the same transaction and come to the same conclusion. If a node gets a different random number than another node, they can't come to a consensus and the transaction will fail.

This means randomness on-chain must be derived from data that all validators agree on. Most often, this is data which is already present on the blockchain.

Now the problem is as follows: if the data is present when the transaction is run, then someone with access to the data can know the result of the transaction before the transaction is confirmed. And if someone knows the result of the transaction, then they can simply decide not to play if they would lose, or can modify the result to their advantage.

In addition to the above, there is the issue of the Switchboard or Chainlink VRF services which can be used to obtain randomness off-chain. However, these services cost money per query and have latency as well. With 4 queries per game and games happening all the time, the cost and latency would be prohibitive.

So the basic question that I have to answer is: how do you obtain the data that is unpredictable when the player commits to the game, but deterministic and verifiable when the outcome is decided? And how do you obtain it without buying the external service on each single round?

I tried four different ways of doing it before finding a working solution.

---

## Approach 1: Using the Recent Blockhash

**How it works:** The most recent blockhash is available to every transaction through the Clock sysvar. This blockhash may be used as a seed for a random number generator. It looks random, changes every slot, and everyone agrees on it.

**Why it failed:** The blockhash will be known before a confirmation of the transaction occurs. A technically savvy user can attempt to simulate the transaction locally with a `simulateTransaction` RPC call. This will run the same logic as if this were a real transaction, and they can see exactly who will be removed. If they can see that they are the one getting removed, they can simply choose not to submit the transaction. They can wait for the next block and try again with a different blockhash.

This is not a theoretical attack. Anybody with basic knowledge on how to develop on the Solana network and a few lines of code can do this. You do not need to be a validator, and you do not need to have access to anything. You simply need to know how to make a call to an RPC endpoint.

**Verdict:** Too easy to manipulate. Not suitable for any application where the outcome matters.

---

## Approach 2: External VRF Services

**How it works:** There are a few programs offering a service called a Verifiable Random Function (VRF) on the Solana blockchain, including Switchboard and Chainlink. You make a request to the oracle, it generates a random number off-chain using cryptography, and it sends it back to your program. The result comes with a proof that anyone can verify, showing the oracle did not cheat.

**Why it did not work for this use case:**

- **Cost.** Each request to the VRF costs SOL. With 4 rounds per game and the games running continuously, the costs add up very quickly. This either falls on the player (making the game more costly) or the project (reducing its sustainability).

- **Latency.** The oracle has to receive your request, generate the random number, create the proof, and then send a new transaction to your program. This process takes at least a few seconds. In a fast-paced game where people are waiting and watching, waiting a few seconds for each round to pass is not fast enough.

- **External dependency.** Your game is no longer independent as you rely on the third-party service. If the oracle is down or changes its prices or API, your game will no longer be operational. This is outside of your control. This is a big problem if you're planning to run the game 24/7.

- **Integration complexity.** The requirement for a VRF oracle also entails additional accounts and error handling for situations where the oracle does not deliver. This adds a lot of complexity to the smart contract code.

**Verdict:** The VRF services can be used for applications that require randomness less often, like NFT mints or lotteries. However, for a game that requires many random results per session and runs continuously, it would be impractical due to these costs and dependencies.

---

## Approach 3: Random Historical Blockhash from Sysvar

**How it works:** Solana also stores the last blockhashes in a sysvar. Rather than using the last blockhash (which is well-known and predictable), I attempted to use a blockhash further back in the history. The program would calculate a random number between 10 and 150, use that as the index, and retrieve the blockhash.

The idea was that even if the user knew the current blockhash, they would be unaware of which blockhash the program would use. The base of the selection was a random mix of game-related information, so it would be different depending on the game and the game round.

**Why it failed:** All of the above historical hashes are already present when the transaction is being executed. The information contained in the sysvar is publicly available. A knowledgeable attacker can read the entire sysvar, execute the same selection logic locally, determine which historical hash the code would select, and then calculate the result of the elimination.

The attack is the same as Approach 1, just a little more effort is required. The attacker does not have to simulate the blockhash like the attacker did with Approach 1. They can simply read the sysvar and execute the selection algorithm. This requires a few more lines of code, but again, anyone willing to read the code of the program can do so.

The problem is the same as with Approach 1. All the information required to produce the result is available before the transaction is confirmed.

**Verdict:** A step up from using the recent blockhash because it requires more effort to exploit, but still fundamentally broken. Security through obscurity is not real security.

---

## Approach 4: Predefine All Randomness at Game Start

**How it works:** Rather than generating randomness per round, generate all 4 rounds of randomness when the game is first created. Then, store the results on-chain, encrypted or hashed, and reveal them one by one as the rounds play out.

**Why it failed:** If all randomness is pre-determined at game creation, then the entire elimination list will be pre-determined. Even if this information is stored in a hashed form, it still exists on chain in a deterministic form. Anyone with enough reverse engineering or brute force skills on a hashed value (which will be possible if the possible input space is small enough, like "which of 5 players will be eliminated") will be able to get this information.

While it may be possible to use an external service to generate all 4 numbers at once, this does not change the problem. The elimination list will still be pre-determined before round 1 even begins. There will be no unique randomness per round. The result of each round will have been pre-determined minutes ago.

There is also a philosophical problem here: if the result of the game is pre-determined, can it really be said to be a game? Players are not playing against chance; they are watching a pre-recorded video play out.

**Verdict:** Fundamentally flawed. Predetermination removes the core element that makes each round exciting: genuine uncertainty at the moment of play.

---

## The Solution: Future Blockhash Commit-Reveal

After attempting all the above, I developed a strategy to overcome all the problems faced. This strategy uses no outside services, incurs no cost except normal transaction costs, adds no latency, and offers randomness that is both unpredictable and fully verifiable.

The system works in two phases:

### Phase 1: Commit (Trigger)

As soon as the round begins, the smart contract selects a random slot number to be produced in the future. For example, if the current slot is 1000, the program might select slot 1035. The random selection is made between 5 to 80 blocks ahead of the current slot, calculated from the existing game entropy.

The slot number is then stored on-chain as part of the game's account.

At this stage, slot 1035 is not yet produced. In fact, slot 1035 will be produced approximately 14 seconds from now (at 400ms per slot, 35 slots is approximately 14 seconds). No one knows what the blockhash of slot 1035 will be. Not the players. Not the validators. Not even the Solana network itself. The blockhash does not exist yet.

### Phase 2: Reveal

Once the target slot is created and a period of time passes, a second transaction is made. This transaction retrieves the block hash of the target slot from Solana's SlotHashes sysvar. The sysvar holds the hash values for recent slots.

The hash value will be used as a random number for the elimination process. The program uses this value to determine which player is eliminated this round.

The hash value was not available before Phase 1 was run, so there was no way to predict what the hash value would be. The hash value was not under anyone's control before Phase 2 was run, so it can't be changed. The hash value is random and immutable.

### Why This Works

- **At commit time, the future blockhash does not exist.** There is nothing to predict, simulate, or front-run. The data simply is not there yet.

- **At reveal time, the blockhash is already finalized.** The Solana network has already reached consensus on this hash. It is an immutable historical fact. Nobody can alter it.

- **The random offset prevents validator manipulation.** Of course, even if a validator wished to create a certain blockhash for a given slot, they would have to know which slot was being targeted in advance. However, the offset is randomly chosen and unique to each game, so a validator would have to control a wide range of slots to have any hope of impacting the result, which is economically impractical given the validator network on Solana.

- **Each round gets independent randomness.** Because each round commits to a different future slot, every round's randomness is completely independent. Knowing round 1's outcome tells you nothing about round 2.

- **Zero additional cost.** No oracle fees, no external service subscriptions. The only cost is the normal Solana transaction fee for the two transactions, which is fractions of a cent.

- **Minimal latency.** The delay between commit and reveal is just a few seconds (the time it takes for the target slot to be produced). This fits naturally into the game's pacing.

---

## Why SlotHashes Sysvar

The reveal phase must be able to access the block hash of a particular slot. The Solana blockchain offers this through a sysvar called SlotHashes.

The SlotHashes sysvar contains the latest 512 slot hashes. With a slot time of 400 milliseconds, this corresponds to a 3.4-minute window. This is a generous time period to execute the reveal transaction after the target slot has been generated.

I had taken a different approach, which only had access to 150 recent hashes, which was a 1-minute window. While this approach worked, there were a few close calls, particularly during periods of network congestion.

But switching to SlotHashes with a history of 512 slots provided a much larger buffer and made the whole system much more reliable. Even if the reveal transaction takes 30 seconds to confirm during high load on the network, there is still more than 3 minutes left in the window.

The sysvar data is structured as a list of 40-byte elements, where 8 bytes represent the slot number and the remaining 32 bytes represent the hash for that slot. In order to find the hash for a particular slot, the program performs a binary search on the sysvar data. This is efficient and requires a minimal number of compute units.

---

## Archival RPC as an Alternative

However, if for some reason this 3.4 minute window from SlotHashes is not sufficient, there is another approach that can be taken, which is archival RPCs. 

In this approach, archival RPCs store the entire history of the Solana blockchain, which includes all the block hashes from all slots that have ever been produced. Instead of getting the hash from the blockchain itself, we can get the hash from an archival RPC node off the blockchain and use this as an argument for our reveal transaction. 

The smart contract can then verify whether the hash is legitimate by checking it against the blockchain or having the hash signed by a trusted source.

This method has less complexity than developing and maintaining backend infrastructure. It has the same effect as the on-chain sysvar method. It eliminates the time constraint, as archival RPCs may access hashes from any point in history.

This method is especially relevant if you want to extend the window for commit and reveal beyond the 512-slot delay, or if network conditions cause the window to feel tight at times.

---

## Verification and Transparency

One of the strongest advantages of this process is that all of this is publicly verifiable. 

In the commit phase, the target slot number is stored on-chain as part of the game account. Anyone can look this up and see what exact future block was selected. 

Once this block is created, the hash of this block is publicly accessible as part of the Solana blockchain. Anyone can look this up via any block explorer or RPC. 

The program stores the final slot hash as part of the game PDA. This means that the entire randomness trail is stored on-chain forever:

1. The target slot that was committed to
2. The blockhash that was produced for that slot
3. The elimination outcome that resulted from that hash

Anyone can verify the entire process: "The program committed to slot X. Slot X produced hash Y. Hash Y, when processed through the elimination algorithm, resulted in player Z being eliminated."

This level of transparency is very hard to achieve with external VRF services. With the oracle, the randomness is generated off-chain in a black box. You get a proof that the oracle followed its protocol, but you cannot independently recreate the randomness from publicly visible blockchain data. With this method, everything is visible and verifiable with nothing more than a Solana block explorer.

---

## Implementation Options for the Reveal Step

The reveal transaction needs to be submitted after the target slot has been produced. There are three practical ways to handle this:

### Option A: Cranker (Decentralized)

A cranker is a bot that constantly monitors the list for a pending reveal. When it finds a pending reveal, it reads the target slot from the account associated with the game, waits for the target slot to arrive, and sends the reveal transaction.

The cranker determines how long it needs to wait using the `getBlockTime` method and the target slot. It then sends the reveal transaction at the correct time.

If no cranker sends the transaction in time, there is a fallback method. Players can restart the commit process using a new target slot. This way, the game will not get stuck if all the crankers are down.

This is a good option for decentralization because anyone can run a cranker. The disadvantage is that there needs to be at least one cranker running at all times.

### Option B: Backend Workers

Your own backend service watches the blockchain for games waiting to be revealed. When a target slot is generated, your backend sends the reveal transaction itself.

Your backend workers can batch together several reveals, revealing all the games waiting every few seconds. This is efficient and reliable because you're managing your own infrastructure.

The drawback is that your backend needs to be up and running. If your backend is down, reveals will not happen until your backend comes back up.

### Option C: Archival RPC (Recommended)

The simplest approach with the least number of moving parts.

Rather than scanning for target slots in real time, you use an archival RPC call to retrieve the blockhash at any time the reveal is required. Even if the target slot has aged out of the SlotHashes sysvar, it is still possible to retrieve it via an archival RPC.

There is no longer a need to run dedicated cranker bots or backend infrastructure. Anyone can trigger the reveal transaction at any time, provided they have access to an archival RPC provider.

The cost of course is that you need an archival RPC provider.

---

## Timeout and Edge Case Handling

The SlotHashes sysvar only stores 512 slots of history. If nobody provides the reveal transaction prior to the target slot expiring from this history window, it is no longer possible to read the hash on-chain (except via archival RPCs).

The deadline mechanism:
The reveal must be made within the target slot plus 500 additional slots. I add 500 slots instead of the full 512 slots for a buffer. This ensures the hash does not expire while the reveal transaction is still being verified on the network.

If the deadline is missed:
- The game does not stall. My program provides a mechanism for the user to initiate a new commit with a fresh target slot.
- Essentially, the game starts over. A new future block is selected, and the reveal process begins again.
- This means the worst-case scenario is a brief delay, rather than a stalled game.

This translates to about 3.3 minutes. This is more than enough time for the cranker/backend to submit the reveal, even in the case of congestion.

If using archival RPCs for the reveal, the timeout is not an issue. The blockhash will be accessible forever via the archival node, and the reveal may be made at any time.

---

## Fair Selection: Rejection Sampling

Now, once I have a random hash generated from the blockhash, I need to convert it into a fair player elimination. This is simple, you think. You think you can simply do `random_number % number_of_players` and you're done.

There is a subtle but important problem with this approach, and it is called modulo bias.

Let's take a simple example. Assume you have a random number between 0 and 9, i.e., 10 values. Assume you have 3 players. If you do `random_number % 3`, you get the following:
- For player 0, you get 0 when random is 0, 3, 6, or 9. That is 4 out of 10, i.e., 40%.
- For player 1, you get 1 when random is 1, 4, or 7. That is 3 out of 10, i.e., 30%.
- For player 2, you get 2 when random is 2, 5, or 8. That is 3 out of 10, i.e., 30%.

In this simple example, player 0 has a greater chance of being eliminated. That is not fair.

In practice, with 64-bit random numbers and 5 players, the bias is extremely small. But "extremely small" is not the same as "zero." And in a game where real money is at stake, even a tiny systematic bias is unacceptable.

I solve this with rejection sampling. Before using the random number, the program checks if it falls within the largest range that divides evenly by the total weight of all players. If it does not, the program rehashes the seed and tries again with the new value.

In code, this looks like: calculate `max_valid = MAX_UINT64 - (MAX_UINT64 % total_weight)`. If the random value is below `max_valid`, use it. If not, hash the seed again and check the next value.

The rejection rate is astronomically low for realistic values (less than 0.0000000001%), so this adds no meaningful computational cost. But it guarantees that every player has exactly the same probability of being eliminated, with zero bias.

---

## Summary

Building fair randomness on Solana took me through four failed approaches before I found one that works. Each failure taught me something:

1. **Recent blockhash** taught me that any data available at transaction time can be predicted and exploited.
2. **External VRFs** taught me that outsourcing randomness brings cost, latency, and dependency problems that do not scale.
3. **Historical blockhashes** taught me that reading from existing data, no matter how cleverly you select it, has the same fundamental flaw as using the recent blockhash.
4. **Predefined randomness** taught me that locking in outcomes early removes the per-round unpredictability that makes a game fair and exciting.

The future blockhash commit-reveal approach solves all of these problems:

- **Zero cost** beyond normal transaction fees
- **Minimal latency** (a few seconds between commit and reveal)
- **No external dependencies** (uses only Solana's built-in SlotHashes sysvar)
- **Manipulation resistant** (the blockhash does not exist at commit time and cannot be changed at reveal time)
- **Fully verifiable** (every step is recorded on-chain for anyone to audit)
- **Fair selection** (rejection sampling eliminates modulo bias entirely)

The idea is quite simple: instead of looking for randomness that already exists on the blockchain and hoping that nobody can predict it, you should bet on a piece of information that does not exist yet on the blockchain. And then you should wait for the blockchain to generate it. The blockchain is your random number generator, and the passage of time is your guarantee.

---

*Written based on my work as a Solana smart contract developer at ultimo.gg.*
