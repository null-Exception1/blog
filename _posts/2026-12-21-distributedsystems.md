---
title: My Review of MIT 6.5840 Distributed Systems Course with Go
date: 2026-12-21 00:00:00 +0000
categories: ["Distributed Systems","Go"]
tags:
  - systems
  - distributed systems
  - go
  - 6.5840
math: true
---


# A little context on what this is

So for anyone who isn't that deep into this niche, here's a summary on what mit 6.5840 actually is

```
MIT 6.5840 (formerly 6.824) is a graduate-level computer science course at MIT focused on distributed systems—how multiple computers work together as a single system and stay reliable even when machines or networks fail.
```

The course is generally considered hard not necessarily because of the material, but the insane amount of debugging and practical gains to recreate a research paper from scratch. It's a graduate level course. Why am I doing this you might ask?

Is this because ->

- This course rewards you with deep conceptual knowledge stepping into the world of distributed systems.
- It provides the 80% of issues you will encounter when you build and debug your own systems, which is an incredible learning experience
- And has a thorough testing suite paired with material that's self learnable
- Or am I just really interested to see what a graduate level course teaches at one of the most elite institutes in the entire freaking world?

So yeah some of these reasons. Most people that do take this course are self learners who are advanced enough to do this in their 3rd or 4th year coming from a normal operating systems background. Although it's not really a pre-requisite to be advanced, it does require hands-on working knowledge of Go and the iron will to beat Zeus one on one.

This blog will cover some of my struggles with the course. Now, unfortunately I can't share my solutions as it goes against the spirit of the course kept online. But what I can do is show some handy debugging tips for people who want to try this course, my own personal flaws in the code that i wrote, some of my thought process behind how i handled it.

```
Completing MIT 6.5840 typically takes 13 to 15 weeks (one full semester) for enrolled students, or roughly 120 to 180 hours of focused self-study.
```

Now as you can imagine, I didn't infact take 13-15 weeks to finish this course. It took me 2 weeks of absolutely STRUGGLING against bugs. The code I wrote was rushed and definitely would've cracked under real pressure of even more thorough testing than the test suite that is already provided. 

The main thing I did were the Labs which are incredibly rewarding when you complete them properly. I also took it upon myself to use absolutely no LLM to write any code as its pretty obvious - this entire thing is to challenge myself, so it defeats the point.

My personal goals from this were to just gain knowledge on what real distributed systems engineering looks like. Fault tolerant engineering seemed like an interesting topic to me. As I'm looking over the notes that i took throughout the entire course, I realise now that I probably overdid it and I shouldn't have sat down to completely grind out a full graduate course in a timeline that didn't make sense. Hindsight's 20/20.


Let's begin

# MapReduce

### What is MapReduce?

```
MapReduce is a programming model and an associ-
ated implementation for processing and generating large
data sets. Users specify a map function that processes a
key/value pair to generate a set of intermediate key/value
pairs, and a reduce function that merges all intermediate
values associated with the same intermediate key. Many
real world tasks are expressible in this model, as shown
in the paper.
```

Probably for the best I explain this one

![alt text](../assets/images/image-1.png)

so this comes from the actual MapReduce paper that Google published a while ago

* Basically Google was running into this consistent problem where they'd have to split their workloads onto many machines, have them be fault tolerant and pick up left over jobs from each other, then reduce them to results.

* Standard large scale data processing like videos, AI training, etc. would fit these tasks.

* So they built a standardized way to do all of that because a single paper would help them not reinvent the wheel from scratch everytime. The concept is simple and easy to explain so when it comes down to it, many engineers can easily find the resemblance of it in other problems and can communicate what they want done.


So MapReduce by itself is comprised of 2 stages -> Map and Reduce. Suppose we're doing a large scale "word counting" operation.


Our Map function would look like this generally look like this

```
map(String key, String value):
// key: document name
// value: document contents
  for each word w in value:
    EmitIntermediate(w, "1")
```

Basically Map outputs the **raw outputs** of any worker into a local file/ remote file system and then a reducer (commonly also one of the workers that has finished mapping) picks it up from there to start **reducing**

```
reduce(String key, Iterator values):
// key: a word
// values: a list of counts
  int result = 0;
  for each v in values:
    result += ParseInt(v);
  Emit(AsString(result))
```

This reduction in particular just counts the **frequency of the word**

So in total it comes out to

```
map (k1,v1) → list(k2,v2)
reduce (k2,list(v2)) → list(v2)
```

> As you can guess this is a very simple solution to implement

And with a bit of fault tolerance, like **failing workers** -

```
...
Worker Failure - from the paper
The master pings every worker periodically. If no re-
sponse is received from a worker in a certain amount of
time, the master marks the worker as failed. Any map
tasks completed by the worker are reset back to their ini-
tial idle state, and therefore become eligible for schedul-
ing on other workers
...
```

### Solution & Thought process

This was my first time working on any assignment in general so it was a little bit of a steep curve to get accustomed to what the instructions were

The RPC I used looked somewhat like this -

```go
type TaskRequest struct { // worker sends a TaskRequest every few seconds polling for an answer
	Donelast int // If this isn't our first time
}
```

You can see that, in the **polling** workers do - which is basically just pinging the **coordinator server** again and again asking for a new job, I added a DoneLast field.

You see, every request generally costs a bit of bandwidth, so it's better if you do more stuff with fewer requests. So i made a pivotal decision that basically says 

> Hey, now everytime that you, a worker, asks for a job from the coordinator, you will also send them the ID of what job you did last

This basically lets the coordinator note down what jobs are done yet. And we waste less time and requests trying to wrap up the fact that a task is finished or not

```go

type TaskGiven struct { // this is what the coordinator replies back when a TaskRequest comes
	Tasknumber int        // task number
	Filename   string     // the file we need it to process
	LeftToGive bool       // Do we have any more jobs to give out yet? (phase transition)
	Nreduce    int        // number of reducers
}

```

The workers don't actually stop at the last job. They keep pinging regardless so with the next TaskRequest they get to insert their last task aswell as recieved the fact that they can send a `PhaseRequest` now that LeftToGive is false.

As soon as a worker is done with their own job, and coordinator returns `LeftToGive` as false, which means there's no more jobs to give out, the worker sends out a `PhaseRequest` - which guides the transition between mapping and reducing

```go
type PhaseRequest struct {
}
```

This is pretty much empty and the coordinator notes down the workers that are completely ready to go into **reducing stage** or not.

```go
type PhaseReply struct {
	Total int
	Start bool
}
```

PhaseReply basically sends over the `total` of files that we need to process, along with a condition that basically defines whether we need to start reducing stage or not

and of course, the Coordinator does the bookkeeping in a nicely made Boolean array (type thing) which has each index as the Task ID - which is something i picked up from my time in DSA


```go

type TaskStatus struct {
	done       bool
	dispatched time.Time // added later because we need a timeout for the workers crashing
}

done:               make([]TaskStatus, len(files))

``` 


Once all the workers send a PhaseRequest on their own, it means we can sync up all the workers nicely and then send back Start=true. Then reduction starts, which is more or less like the Mapping phase, just shorter and with fewer notes -

```go

type ReduceRequest struct {
	Donelast int
}

type ReduceGiven struct {
	Y          int
	LeftToGive bool
}
```

This also incurs an `EndPhase` request (which honestly as new RPC itself wasn't needed, but i did it nonetheless)

### Let's talk failure modes

>Okay, what if a worker crashes while mapping/reducing?

TaskStatus has a dispatched timestamp which allows the coordinator to check if the worker has been timed out yet, it turns its LeftToGive to true, which when a new TaskRequest poll arrives, another worker will carry the job away to do it a second time.

>What if a worker is delayed?

If the older worker comes back after a longer period of time with the task completed but was timed out before, the request is ignored as duplicate work has been done.


>What if reducing isnt finished and the workers exit early after being done with their jobs, and then no one is left to pick up the retry-jobs.

The PhaseRequest was exactly for this reason, it allows the workers to stay online even when there's nothing to do because there is a POTENTIAL that a job might come by.

There was also another thing i missed which is that the most important part about workers that crashed is keeping the work that was done in a temporary file, that is atomic, so you don't end up overwriting or counting doubles.

```go
tmpFiles := make([]*os.File, taskgiven.Nreduce)
for Y := 0; Y < taskgiven.Nreduce; Y++ {
  tmpFiles[Y], _ = os.CreateTemp(".", "mr-tmp-*")
}

for _, kv := range keys {
  Y := ihash(kv.Key) % taskgiven.Nreduce
  tmpFiles[Y].WriteString(fmt.Sprintf("%v %v", kv.Key, kv.Value) + "\n")
}
```

Plus the naming convention of the files themselves after mapping makes it easier for reducers to quickly do their jobs.

`mr-FILEINDEX-REDUCESHARD`

### Review


Overall, a classic simple task, for Lab 1 - generally pretty easy and good amount of introduction to how coordination works and 1-2 failure modes that doesn't overwhelm a student.


# Key Value Server

In very simple terms - it's just a `map` that is controlled remotely by clients that are trying to read & modify a bunch of values of keys. The main concept that was involved here was Optimistic Locking.

Suppose you, as a client put something into a key with version 1.

```
key -> value (version 1)
```

If later you have to change that value, you'd need to send a put Request that is of the same version.

```
PUT {key:key, value:new_value, version:1}
```

This basically makes sure that the server confirms that the client knows what version the key is currently at before modifying it. so it grants that access to move it up one version..

Now the key is version 2

```
key -> new_value (version 2)
```

BUT now imagine the same scenario but 2 clients try to modify the same key at the same time. Since both of their PUT requests were of version 1, whichever request server gets first, moves it up one version, so now the the key is version 2.

And since the key is version 2, the second client whose request arrived at the same time, is ignored as they don't have the right version to edit, hence not allowing the change to happen.

This also involves a bit of **mutex locking** because you'd need to make sure a race condition doesn't happen in between versions.


```go

type PutArgs struct { // Send when we want to Put something
	Key      string
	Value    string
	Version  Tversion
	Lockname string
	Id       string
}

type PutReply struct { // Did the put work?
	Err Err
	Id  string
}

type GetArgs struct { // Send when we want to GET something
	Key string
}

type GetReply struct { // Did the Get work?
	Value    string
	Version  Tversion
	Err      Err
	Lockname string
	Id       string
}

```


An arbitrary concept I had trouble getting hold of was locking - because it wasn't explained well enough to me. So basically what happens is a function called Acquire()

```go

func (lk *Lock) Acquire() {
	for {
		value, version, err := lk.ck.Get(lk.held)
		time.Sleep(100 * time.Millisecond)
		if value == "free" || value == lk.id || err == rpc.ErrNoKey {
			err := lk.ck.Put(lk.held, lk.id, version)
			if err == rpc.OK {
				return
			}
		}
	}
}
```

It is basically when a client is trying to write their own special Lock's name into the value field, and hope that it succeeds so that it can acquire full control of that key for the duration it wants without other clients bothering it.

So first thing in order what happens is a Get

* Get basically asks 
> Hey do you think this key might be free? I'm trying to acquire it

* Get rewards us with 2 precious bits of info - the value of the key and the version. The version tells us what we need to use for Put next time, and value is what tells is (if its not named `free`) is if its taken or not.

* If it's free, try for a Put. Put your own special Lock's name into the field. As soon as we get OK, we have now acquired that key, because it is no longer named `free`.

And to release we can just Put `free` into the key

```go

func (lk *Lock) Release() {
	_, version, _ := lk.ck.Get(lk.held)
	lk.ck.Put(lk.held, "free", version)
}
```

There's not a lot of failure modes for this, because it's a relatively simple task. Infact the moment I was done, I questioned myself "Wait, this was it?"

Of course, I was oblivious to what was about to arrive next


# Raft

*sighs*

Have you ever thought about all your nightmare scenarios... all rolled into one?

That's Raft for you.. it's the ultimate masterclass in attempting to solve all nightmare scenarios that can happen. It's one of the most common fault-tolerant consensus system designs that exists today.

Raft is a consensus algorithm - which means that a group of servers reach a consensus about a certain state held in memory, and keep it confirmed. This helps when you're keeping valuable data on servers which are prone to crashing, delays and restarts. 

```
...
A replicated service achieves fault tolerance by storing complete copies of its state (i.e., data) on multiple replica servers. Replication allows the service to continue operating even if some of its servers experience failures (crashes or a broken or flaky network). The challenge is that failures may cause the replicas to hold differing copies of the data. 
...
```

Assume that you're applying a command on one machine. But the leader machine instead sends that command to multiple servers first, once a majority of those servers have appended that to their log, they commit it to memory, so now a majority of the servers have the same amount of commits, and the remaining servers will catch up eventually. 

Alright so while reading the [extended Raft paper](https://pdos.csail.mit.edu/6.824/papers/raft-extended.pdf) (which you should read if you have the time btw), something that hit me was there was another that existed algorithm before this called Paxos. Apparently Raft was created because Paxos was too complex for students to understand. The entire paper started with those concerns. Paxos was built so complex that people took it upon themselves to create a new system design called Raft and then conducted actual studies with studies to prove that theirs was better.

Which I found pretty funny.

So how does it work?

### Basics of Raft


![alt text](../assets/images/image.png)

So in the Raft consensus algorithm, each server can be one of the following states

* Candidate
* Follower
* Leader


-> Each `term` has one leader. A `Leader` is the server that the client connects to, because it's the main coordinator. It's the one that sends new log entries to the `Follower` servers, by sending an `AppendEntries` request. It's elected at the beginning of a `term`.
-> An election begins with a `RequestVote` that `Candidate` servers send out in order to attempt to get the most votes. Usually a fit `Candidate` has more votes when it has the most log entries (has more up to date data on it). This basically makes it so that a new leader doesn't have outdated information. Once a `Candidate` gains majority votes via `RequestVote` they become a `Leader`
-> If a `Candidate` server has the same or lower `term` when recieving `AppendEntries` it immediately turns into a `Follower` and passively listens for `AppendEntries` heartbeats till theres new entries.
-> Latest `term` Candidates have priority and they become leaders always.

This doesn't even begin to scratch the surface of the complexity of cases that can happen. But these are just the main states you find them in.

![alt text](<../assets/images/image copy.png>)

Usually the normal state looks like this, and if the `Leader` crashes, then after a timeout, `Follower`s become `Candidate` servers looking for a new leader. When this `Leader` comes back, it has an higher `term` number so it retriggers an election.

I hope you gained some ground on self healing properties of this system.

## Solutions & Thought Process

### 3A

So the first part is making the election system with heartbeats. The test itself asks which servers are leader by running a command periodically in which we return `isLeader`.

First bug i ran into was this -

>forgot the exception where a requestvote from a newer term triggers a re-election of the old leader and followers on the older term

```go

if args.Term > rf.currentTerm { // A candidate of a higher term has asked us to participate in an election
		//fmt.Printf("[%v] Candidate of higher term asked us to participate in election \n", rf.me)
		// Start the campaign timer only when first becoming a candidate. Resetting it on
		// every higher term lets peers with stale logs starve the one that can win.
		if rf.currState != Candidate {
			rf.sinceLastRequestVote = time.Now()
		}
		rf.currState = Candidate // Usually currState is set to Follower (but i interpreted the Raft algorithm my own way, still works)
		rf.setCurrentTerm(args.Term) // Let me participate in their term
		rf.setVotedFor(-1)
		rf.selfVotes = 1
	}
```

The main issue here was just that when a `Follower` is timed out or disconnected from the `Leader`, it turns into a `Candidate` with `term+1` as it's new `term`. But my `Follower`s were refusing to listen to the new `RequestVote`s coming in because i hadn't put the condition above yet.

```go

if rf.votedFor == -1 && rf.currState == Candidate && rf.currentTerm == args.Term {
  // Handle a RequestVote from a current election
}
```

This was the thing handling it so it kept refusing. `term` update guards especially with multiple handlers needs to happen otherwise it can cause refusals with no real errors or anything.

Always remember to debug these cases by printing the current `term`, the server `id` and the RPCs they send


### 3B

So right here i wrote down something in my notes that was pretty stupid looking back

>Are we putting the AppendEntries call in Start() func itself, or are we using the ticker bg loop (important pivotal decision)

So `Start()` function is what the test runs everytime it wants to append one entry. You normally send an `AppendEntries` request when you're appending an entry and as of this time i was debating whether i should waste extra coding `AppendEntries` sender into the Start function, or put it in the `ticker` goroutine that ran every 100 ms. 

Now the obvious answer - looking back in hindsight - is a heartbeat `AppendEntries` in the `ticker` goroutine, and a proper `AppendEntries` in the Start() function. But i put it into the `ticker` goroutine.

This didn't affect me much but the problem is later when i was debugging `kvraft`, it had one test that tested the speed of the entries and committing. And it failed immediately because the average speed was obviously limited to 100 ms/op, and it was supposed to be near 33.33 ms/op. and i miserably had to set the `ticker` delay to 25 ms just for it to pass. The assignment rules explicitly say that AppendEntries heartbeats usually should be around 10 times a second, so i felt a bit queasy doing it.

At the time, I wasn't aware that it was because of this, but now i'm aware. More you know.

Secondly -

>NEVER PUT A F###### MUTEX IN AN ANONYMOUS GOROUTINE AS LOCK AND DEFER HOLY ####

Yeah. I spend too long wondering why it all deadlocked on me. use Mutexes wisely.

>if you return in the middle of a locked mutex it WILL #### YOU OVER

Excuse my language, i was a bit tired of these bugs appearing. But yeah if you do a return while mutex is locked and don't defer it, then it just stays locked forever, deadlocking.


Another thing I realised very soon - 

>also the ok := thing where some calls dont come back (very stupid)


So the entire point of testing is that RPC is supposed to be unreliable as it's one of the testing habits, so some calls don't return at all. if you don't care for these cases you're easily going to setup bugs and forget about them. The bottom line is to just setup an if condition with a println statement, then when that case gets triggered when you come back to taking care of it, you can easily find the reason why.

For a long time I kept wondering why the reply was empty after which i realised it was just because nothing came back and it was just the reply variable I specified beforehand.


>terms dont switch so you end up with an outdated votedFor

Next one of the more insane bugs was that since we were only switching terms once after we turned `Candidate` instead of everytime we sent a `RequestVote`, it meant that the server that our server votedFor didn't get a reset. And the fix to this is what later led to the next bug.

### 3C

Now that you've come here, the real bug comes here in shape.

since votedFor or `selfVotes` (amount of votes a server had) wasn't getting reset before newer `RequestVote`s, it allowed stale followers to become `Leader`. And this became very annoying quickly because this showed up in the form of a stale log leaving me wondering if my log implementation was the issue or the election.

Eventually i figured out that it was the election itself and the elected leader didn't hold the proper entries.

```go

func (rf *Raft) startElection() bool {

	//..... more code .....
	rf.setCurrentTerm(rf.currentTerm + 1) // new term on every attempt
	rf.setVotedFor(rf.me)                 // vote for self
	rf.selfVotes = 1
	rf.sinceLastRequestVote = time.Now()

  //..... more code .....

	return true
}
```

I also learned that you should be careful of small sleeps (even milliseconds) because new stuff can happen right after. So it incurs a little more time to properly take place.


>always check if the AppendEntries entries log's term matches the term of your log

Yeah so this is true. Because one of the main rules i forgot from the paper was - At the same log `index` and same log `term`, the command should always be the same, that's a property of Raft. Minor bugs but nothing too bad.


Raft is the perfect example of how setting up short term code can completely cook your future coding behaviours, it forces you to think long term and cleaner. Because catching a 3A bug in 3C is one of the worst feelings, period.


>only accept request votes if your logindex bigger

This is the only way that a `Leader` gets elected whose log is completely up to date. This is because `Candidate`s dry out someone elses votes if their log is worse than its own.


![alt text](<../assets/images/image copy 2.png>)

So this is the part where the assignment recommended that for `log` recovery, we implement a proper guiding system where the `Follower` sends hints to the `Leader` about how to go about recovering and making its log entries up to date.

This was probably one of the more complex codes ive written because there's a lot of things that can go wrong.

```go
// Leader side interaction
if reply.XTerm == -1 {

  rf.nextIndex[ind] = max(reply.XLen, 1) // always guard it

} else {

  idx := -1
  for j := len(rf.log) - 1; j >= 0; j-- { // loop basically checks the first last idx of that Term from the left
    if rf.log[j].Term == reply.XTerm {
      idx = j + rf.lastIncludedIndex // absolute
      break
    }
  }

  if idx != -1 { // if we could find it in our logs
    rf.nextIndex[ind] = idx + 1
  } else {
    rf.nextIndex[ind] = max(reply.XIndex, 1) // prolly in a snapshot, it's alright
  }

}
```

See the thing is it keeps sending back guesses. Like one of the bugs was that matchIndex started going negative. And things are especially made worse with `3D` and Snapshot Features which requires you to handle a global index instead.

```go
// Follower side interaction when PrevLogIndex doesn't match.

else {
  //fmt.Println("args.PrevLogIndex", args.PrevLogIndex, "args.PrevLogTerm", len(rf.log)-1)
  //fmt.Println("len rf.log", len(rf.log))
  //fmt.Println("PrevLogIndex not the same or the Term not the same")
  reply.XLen = rf.lastLogIndex() + 1
  if args.PrevLogIndex <= rf.lastLogIndex() {
    reply.XTerm = rf.termAt(args.PrevLogIndex)
    reply.XIndex = -1
    for index := range rf.log {
      if rf.log[index].Term == reply.XTerm {
        reply.XIndex = index + rf.lastIncludedIndex // absolute
        break
      }
    }
  } else {
    reply.XTerm = -1
    reply.XIndex = -1
  }

  reply.Success = false
}
```

I had to setup persistence - so server restarts, crashes, whole shebang needs to be handled by `persist()`. Now instead of setting these variables manually, i was recommended to use getters and setters because persist() handling was making the code extremely unclean.

So I made this part aswell - 

```go
// Helpers
func (rf *Raft) setCurrentTerm(currentTerm int) {
	rf.currentTerm = currentTerm
	rf.persist()
}

func (rf *Raft) setVotedFor(votedFor int) {
	rf.votedFor = votedFor
	rf.persist()
}

func (rf *Raft) setLog(log []LogEntry) {
	rf.log = log
	rf.persist()
}
```


### 3D

>with snapshots index has to be GLOBAL NOW

So yeah this was one of the main issues because a large part of my code up till this point just relied on raw indexing, and making helper functions is what really sped up this process

```go
// absolute index of the last entry
func (rf *Raft) lastLogIndex() int {
	return rf.lastIncludedIndex + len(rf.log) - 1
}

// term of the last entry
func (rf *Raft) lastLogTerm() int {
	return rf.log[len(rf.log)-1].Term
}

// term at an absolute index (valid for lastIncludedIndex <= i <= lastLogIndex())
func (rf *Raft) termAt(i int) int {
	return rf.log[rf.slicePos(i)].Term
}
```

>off by one errors in slicing the log

So when you pick a part of the log that needs to be Snapshotted, you try to maintain the last included index, and the last included term for the log right after it does. This leaves some off by one errors (which shouldn't have happened but still) because of some confusion with how I was handling `lastIncludedIndex`.


main thing to keep is this guard right here

```go
if index <= rf.lastIncludedIndex || index > rf.lastLogIndex() {
		return // if index is trying to snapshot something that's already snapshotted OR it's too far ahead of what we have already
	}
```

self explanatory because `index` is given in the parameters of Snapshot

```go
newLog := make([]LogEntry, 1) // slot 0 = boundary entry
newLog[0] = LogEntry{Term: term}
newLog = append(newLog, rf.log[rf.slicePos(index)+1:]...) // slice and add

rf.log = newLog
```

the `InstallSnapshot` RPC is not much to worry about, It's something that `Leader` sends `Follower`s when it needs them to install a snapshot that the leader has that the other followers don't. it's much easier than sending all the log entries and avoids crazy levels of conflicts with new servers coming in after days.


Another subjective choice I made was putting the applying of the snapshot in the `background` loop which usually takes care of applying the log entries and everything


speaking of which don't lock before putting into a channel, or time.sleep or anything really

```go
rf.mu.Unlock()

for _, msg := range msgs { // prime reason we do it later was cuz lastApplied was vulnerable in between the for loop
  rf.applyCh <- msg // now if blocking happens that's okay with us
}
```

### Conclusion

This was probably one of the hardest hurdles that I had to get through to do Raft. I had more debugging issues but I won't be complaining for the sake of going forward with the other challenges.


# KVRaft

This is basically a Key - Value server that is built on top of our **Raft** server that we just made previously. So if you have any leftover bugs, they're bound to be pushed to their absolute limits now.

## Solutions & Thought process

>before kvraft need to clean up the code

So I did massive code cleanup for readability since i knew that there were going to be major hurdles going forward. Now each reply handler has their own function as the Leader, and doesn't belong in the ticker itself. Also randomly during testing i'd get race conditions i was unaware of still, in raft.go so that i wasn't really happy about.

>rsm.go, you can do these little make channels and give them a size of 1 and function pretty well for blocking

Yeah because i was hoping that i'd manage to utilize the blocking for a channel and recieves by giving it this type

```go
rsm.mu.Lock()
rsm.done[index] = waiter{channel: make(chan any, 1), id: op.Id}
channel_ptr := rsm.done[index].channel
rsm.mu.Unlock()
for {
  select {
  case recieve := <-channel_ptr: // big brain now i can recieve messages without waiting for ticker to check it again
    // ...
  case <-ticker.C:
    // ...

  }

}
```

>rsm is where you drop a small check that you're still leader by the time you've sent a Start or not the same term anymore

If you're not the leader anymore and you're still waiting on a command being done, then you can end up in a permanent loop. So it's important to keep a timeout and keeping checking we're still leader for the same term or not.

```go
case <-ticker.C:
  //fmt.Println("am i still leader?")
  term, isLeader := rsm.rf.GetState()
  if !isLeader || term != startTerm {
    //fmt.Println("not leader anymore", rsm.me)
    rsm.mu.Lock()
    if rsm.done[index].channel == channel_ptr {
      delete(rsm.done, index)
    }
    rsm.mu.Unlock()
    return rpc.ErrWrongLeader, nil
  }
```


>got a lil stuck doing type assertions (apparently you can send a pointer over network, scary stuff)

Yeah i don't know what happened there, moving on.

>then i decided to just say #### it we ball and tested all the testcases

So it cleared up 80% testcases on it's own because of the code i had already designed so it was majorly some of the recovery code that was left over to do properly

>but for testspeed4b i had to set heartbeat to 30 ms (trying to avoid it)

This is also where TestSpeed4B came to bite my decision for not sending AppendEntries in Start()


The retry code wasn't noticing that there could be 2 causes for a retry loop - not just that we're contacting the wrong server for the `Leader` role, or that the server has crashed and we need to move on. Instead of adding a timeout i just let 

```go
fmt.Println("ok ", ok)
if reply.Err == rpc.ErrWrongLeader || !ok {
			//fmt.Println("cant find leader bro (shouldnt happen too much)", ck.leader)
			retried = true
			ck.leader += 1
			if ck.leader == len(ck.servers) {
				ck.leader = 0
			}
			continue
		}

// this cleared out all the partition tests, just by adding || !ok 
```

>turns out i didnt add snapshot or restore code

```
func (kv *KVServer) Snapshot() []byte {
	// Your code here
	return nil
}

func (kv *KVServer) Restore(data []byte) {
	// Your code here
}
```

>there would be many instances where i forget that i had LITERALLY forgotten to see the complete assignment

This is true, as I didn't properly read the code and where I was supposed to write stuff and which functions were my own to edit.


So this cleared out 4C relatively quickly


# ShardKV

So shards are stored in `shard groups` which are basically Raft consensus servers that keep replicated copies of certain shards on that group, multiple groups contain different shards, and when one server or group fails then the shards are moved across to another for load balancing purposes.

Each time shards changed their configuration, an RPC called `ChangeConfigTo` is sent to the shardgrp controller. Then the controller proceeds to Freeze shards, Install them in another shardgrps and Delete shards as functions to update the configuration.

The configuration itself is stored on a KV server from lab 2 - which so that the test client can fetch the current config at any time to see the location of the shards to fetch keys.

Probably one of the harder tasks, because this involved genuine thought - almost on the level of Raft but not as much code.

## Solutions & Thought process


>didnt encounter much problems other than realizing pretty much everything is talking to each other through like 3 wrapper

So basically we had like roughly 3 client.go's chained up calling each others functions which honestly was kind of annoying cuz this meant i had to switch between files more often for reading the chain of command.

>i create a shard everytime a put happens that contains a shard id not found - todo to see edgecases

This was actually one of the bugs that was created because I wasn't putting all 12 shards into the first shardgrp like the assignment suggested, i ended up creating infinite shards (very proud of myself)

>you'd have thought i learned my lesson about terms from raft but no Tnum was getting expired

So one thing i had to be careful about was ensuring that only the latest Config was getting applied. 

this meant putting a gated condition in `DoOp`

```go
...
case shardrpc.FreezeShardArgs:
		args := req
		reply := shardrpc.FreezeShardReply{}
		if args.Num < kv.Tnum {
			reply.Num = kv.Tnum
			reply.Err = rpc.ErrVersion
			return reply
		}
...
```

Doing the same retry deal for FreezeShard, InstallShard, DeleteShard like we did for Get and Put, since it was already written in KVRaft



```go

// client.go

shard := shardcfg.Key2Shard(key) // hash(key) % NShard (this is how normal sharding works)

currentConfig := ck.sck.Query() // Get the current configuration

group := currentConfig.Shards[shard] // get the exact group to contact

servers := currentConfig.Groups[group] // get the servers

clerk, ok := ck.rcks[group] // do we already have a clerk

if !ok {
  clerk = shardgrp.MakeClerk(ck.clnt, servers) // make a clerk
  ck.rcks[group] = clerk
}

err := clerk.Put(key, value, version) // could be clerk on the wrong group (TODO)

if err == rpc.ErrWrongGroup {
  continue
} else {
  return err
}
```

Mostly when it came down to it, it was more or less the same exact thing but with so many more layers because it was now being done through wrappers and extra functions. Everything I had made along the way was being used here so the scope of error was pretty big.

The testcases mostly involved shardgrp controller so majority of testing came from testing concurrent shardgrp movements, proper latest config changes, no mixups in movement, with proper recovery.


>we need to put a fence lock for concurrent controllers that are making a DIFFERENT change because the SAME change doesn't really matter to us much

One of the bugs i got fixated on was that controllers making a different change is what needed to be killed, but same changes are allowed because it doesn't interfere much (FreezeShard keeps the shard locked, InstallShard ignores if the shard was already installed in the first place)


```go

if currentNum < nextNum { // is a change in progress
		if nextMarshal != new.String() { // is the change going to be the same exact one
			fmt.Println("change in progress can't go in between")
			return
		} else {
			fmt.Println("yea sure buddy go on")
		}
	}

```



# Conclusion

And so with this we finish off MIT 6.5840. I hope you were understand some of this because i sure as hell don't want to explain it again.

Aside from this i think around 70% of MIT 6.5840 was pretty unknown to me and it was pretty cool learning some neat concepts on the way. I came to this course originally to see what the hype was about because "Raft is cool" but i left with a deeper understanding that I think would've had I just left off with only lab 3 done.

Thanks for reading!
