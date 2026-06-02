# Labs for level 1 class

## Template for command (up arrow is your friend)
    Invoke-AtomicTest T####.00# -GetPrereqs

***

    Invoke-AtomicTest T####.00# -TestNumbers #
### Part 1
#### Execution
    Invoke-AtomicTest T1204.002 -TestNumbers 1
> Why did it fail? What can you do about it?

***
    Invoke-AtomicTest T1204.002 -TestNumbers 5
> goto C:\Users\Administrator\AppData\Local\Temp\
> Drill down to the numbered directory
> What artifact do you see?

#### What happened?
***
<img width="600" height="800" alt="atomic_test5_full_chain_with_email" src="https://github.com/user-attachments/assets/3e2ca9db-b873-453e-8611-c55e732bf999" />



#### Persistence
    Invoke-AtomicTest T1543.003 -TestNumbers 2
#### Privilege Escalation
    Invoke-AtomicTest T1055.001 -TestNumbers 1
### Part 2
#### Defense Evasion
    Invoke-AtomicTest T1564.001 -TestNumbers 3
#### Discovery
    Invoke-AtomicTest T1518.001 -TestNumbers 1

***

    Invoke-AtomicTest T1518.001 -TestNumbers 2

***

    Invoke-AtomicTest T1518.001 -TestNumbers 5
#### Lateral Movement
#### Collection
    Invoke-AtomicTest T1113 -TestNumbers 6
#### Command and Control
    Invoke-AtomicTest T1106 -TestNumbers 9

***

    Invoke-AtomicTest T1106 -TestNumbers 10

