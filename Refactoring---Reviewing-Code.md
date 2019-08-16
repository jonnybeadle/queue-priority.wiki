## Rename `MsgQ` type to `MessageQueue`
## Rename PopulateQ() -> NewQueue() to follow idomatic constructor pattern and naming convention


### ... and Make channels on `MessageQueue` Buffered to avoid blocking

Buffer size should be x2 size 
```go
func PopulateQ(size int) *MessageQueue { ... }
```
becomes...

```go
func NewQueue(size int) *MessageQueue {
    incoming := make(chan *Conversation, size*2)
    outgoing := make(chan *Conversation, size*2)
    updates := make(chan string)
    done := make(chan string, 1)
    mq := &MsgQ{make(Queue, 0, size*2), incoming, outgoing, updates, done, 0}
    return mq
}
```

## refactor code for starting the `MessageQueue` go routines into a new `Start()` receiver func on the `*MessageQueue`  

```go
func (q *MessageQueue) Start() {

	go mq.Receive()
	go mq.Release()
	go func() {
        for m:= range mq.updates {
            fmt.Printf("\n! mq.update <- m '%v'\n\n", m)
		}
	}()

	go mq.Monitor()
}
```

## Create new `Populate` receiver on `MessageQueue` to allow populating it when the program starts

```go
func (q *MessageQueue) Populate(size int) {
	// populate the queue with random conversations
	for i := 0; i < size; i++ {
		mins := fmt.Sprintf("%vm", random(1, 30))
		//fmt.Println(">> mins : ", mins)
		t, _ := time.ParseDuration(mins)
		//fmt.Println("--- Random time in q ==", t)
		c := &Conversation{
			id:    generateConversationId(),
			vel:   1,
			tiq:   t,
			sla:   sla30m,
			score: 0,
		}
		//fmt.Println("*** new conv *** ", c)
		heap.Push(&mq.queue, c)
	}
}
```

## Rename `Queue` type to `Items` for clarity

```go
type Items []*Conversation

func (i Items) Len() int { return len(i) }

func (i Items) Less(i, j int) bool {
	return i[i].score < i[j].score
}

func (i *Items) Swap(i, j int) {
	a := *i
	a[i], a[j] = a[j], a[i]
	a[i].index = i
	a[j].index = j
}

func (i *Items) Push(x interface{}) {
	a := *i // temp var from the Items
	//p := fmt.Println
	n := len(a)
	//p(n)
	c := x.(*Conversation)
	a = a[0 : n+1] // assign new slice +1 bigger
	a[n] = c       // put new Conversation at back of Items
	*i = a         // assign new Items back to the pointer ref *i
}

func (i *Items) Pop() interface{} {
	a := *i
	*i = a[0 : len(a)-1] // make Items -1 smaller
	c := a[0]            // FILO - get one at the front as we order by SCORE and take from the top of the Items when needed
	// c := a[len(a)-1] // FIFO
	fmt.Println(">>> POP c: ", c.id)
	return c
}
```

## Rename `MsgQ` struct to `MessageQueue` 

> Also rename `queue` property to `items` and define as `[]*Conversation`

```go
type MessageQueue struct {
	items Items
	in    chan *Conversation
	out   chan *Conversation
	updates chan string
	done  chan string
	index int
}
```

## (TBC) Define `interface` types for the behaviours that a MessagingQueue could need (?)

(unsure what this would benefit?)

```go
type MessagingQueue interface {
    Receive()
    Release()
    Len() int
    Process()
    Monitor()
    Display()
}
```

> ^ doesn't really follow SRP or single method interface best practice - maybe this is abstracting it too far for the sake of it at the minute?

> Unless I have a problem there is not yet a need for these interfaces to make it work

## Refactor `go` routine within `main` that generates the random conversations to feed the `MessageQueue`

### Current Approach

```go
public func main() {
    
    ...

	go func() {
		// loop 3 times, create new conversation and wait a random 1-10 sec interval before pushing it down the "in" channel of the Q
		for i := 0; i < 3; i++ {
			waitFor := random(1, 10)
			time.Sleep(time.Duration(waitFor) * time.Second)
			t, _ := time.ParseDuration("1m")
			c := &Conversation{
				id:    generateConversationId(),
				vel:   int64(i + 1),
				tiq:   t,
				sla:   sla30m,
				score: 0,
			}
			newQ.in <- c
		}
    }()
    ...
}
```


Suggest an anonymous func that generates a new Conversation object (based on sleep random timer)
