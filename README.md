# Go Multithreading Lab

A small banking simulation in Go that shows how concurrent access to shared data can go wrong, and how to fix it with channels and mutexes. Each part starts with a customer balance of $1000 and processes withdrawals and deposits.

## Project Structure

| Folder | Description |
| --- | --- |
| `part3_sequential` | Withdrawals run one after another, with no concurrency. |
| `part4_race` | Two goroutines withdraw without a lock, causing a race condition and an incorrect balance. |
| `part5_channel` | Transactions are sent through a channel to a single processor goroutine, which also tracks a bank ledger. |
| `part6_mutex` | Concurrent withdrawals and a deposit are synchronized with `sync.Mutex` and `sync.WaitGroup`. |
| `Screenshot` | Sample output from each part. |

## Requirements

Go 1.25 or later.

## Running

Run any part from its folder:

```bash
cd part3_sequential
go run main.go
```

To see the race condition flagged by Go's race detector:

```bash
cd part4_race
go run -race main.go
```

## Screenshots

**Part 3 – Sequential:** the second withdrawal is correctly declined.
![Part 3 output](Screenshot/part3-sequential-output.png)

**Part 4 – Race condition:** both withdrawals succeed and the balance drops to -$200.
![Part 4 output](Screenshot/part4-race-condition-output.png)

**Part 5 – Channel:** transactions are processed one at a time through a channel.
![Part 5 output](Screenshot/part5-channel-output.png)

**Part 6 – Mutex:** concurrent operations finish with a correct balance of $1300.
![Part 6 output](Screenshot/part6-mutex-output.png)

## Key Concepts

Goroutines, race conditions, channels, `sync.Mutex`, and `sync.WaitGroup`.
