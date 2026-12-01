# Assignment 1: Buffer Management

## Program 1: Banking Transactions Using Shared Memory and Semaphores

**Question:** Implement banking transactions using IPC and demonstrate buffer allocation scenarios involving EMI, withdrawal and deposit.

### Source Code

```c
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/sem.h>
#include <sys/wait.h>

union semun{
    int val;};

struct bank{
    int balance, emi, withdraw, deposit;
    int buffer, freeHead;};

void lock(int id){
    struct sembuf s = {0, -1, 0};
    semop(id, &s, 1);}

void unlock(int id){
    struct sembuf s = {0, 1, 0};
    semop(id, &s, 1);}

int main(){
    int shmid, semid;
    int e, w, d;
    struct bank *b;
    union semun arg;
    struct sembuf s;
    setbuf(stdout, NULL);
    shmid = shmget(IPC_PRIVATE, sizeof(struct bank), IPC_CREAT | 0666);
    semid = semget(IPC_PRIVATE, 3, IPC_CREAT | 0666);
    b = shmat(shmid, NULL, 0);
    b->balance = 500;
    b->emi = 800;
    b->withdraw = 600;
    b->deposit = 1000;
    b->buffer = 1;
    b->freeHead = -1;
    arg.val = 1;
    semctl(semid, 0, SETVAL, arg);
    arg.val = 0;
    semctl(semid, 1, SETVAL, arg);
    semctl(semid, 2, SETVAL, arg);
    printf("Initial Balance: %d\n", b->balance);
    printf("Hash Queue: B10\n");
    printf("Free List: NULL\n");

    e = fork(); /* EMI Process */
    if(e == 0)  {
        lock(semid);
        if(b->balance < b->emi)    {
            printf("\nEMI: Scenario 4 - Hash Miss, Free List Empty\n");
            printf("EMI: Insufficient balance. Sleeping...\n");
            unlock(semid);
            s = (struct sembuf){1, -1, 0};
            semop(semid, &s, 1);
            lock(semid);     }
        b->buffer = 1;
        b->freeHead = -1;
        b->balance -= b->emi;
        printf("EMI: Balance = %d\n", b->balance);
        b->buffer = 0;
        b->freeHead = 0;
        printf("EMI: B10 released\n");
        printf("Free List: B10 -> NULL\n");
        unlock(semid);
        shmdt(b);
        exit(0);   }

    w = fork();  /* Withdrawal Process */
    if(w == 0)  {
        lock(semid);
        if(b->balance < b->withdraw)  {
            printf("\nWithdrawal: Scenario 5 - Hash Hit, Buffer Busy\n");
            printf("Withdrawal: Insufficient balance. Sleeping...\n");
            unlock(semid);
            s = (struct sembuf){2, -1, 0};
            semop(semid, &s, 1);
            lock(semid);        }
        b->buffer = 1;
        b->freeHead = -1;
        b->balance -= b->withdraw;
        printf("Withdrawal: Balance = %d\n", b->balance);
        b->buffer = 0;
        b->freeHead = 0;
        printf("Withdrawal: B10 released\n");
        printf("Free List: B10 -> NULL\n");
        unlock(semid);
        shmdt(b);
        exit(0);    }

    d = fork();  /* Deposit Process */
    if(d == 0){
        lock(semid);
        b->balance += b->deposit;
        printf("\nDeposit: +%d\n", b->deposit);
        printf("Deposit: Balance = %d\n", b->balance);
        b->buffer = 0;
        b->freeHead = 0;
        printf("Deposit: B10 released\n");
        printf("Free List: B10 -> NULL\n");
        unlock(semid);
        s = (struct sembuf){1, 1, 0};
        semop(semid, &s, 1);
        s = (struct sembuf){2, 1, 0};
        semop(semid, &s, 1);
        shmdt(b);
        exit(0);}

    waitpid(d, NULL, 0);
    waitpid(e, NULL, 0);
    waitpid(w, NULL, 0);
    printf("\nFinal Balance: %d\n", b->balance);
    shmdt(b);
    shmctl(shmid, IPC_RMID, NULL);
    semctl(semid, 0, IPC_RMID);
    return 0;
}
```

---

## Program 2: Buffer Block Allocation Using Memory Pool

**Question:** Write a program to allocate a buffer block, store a string in it and display the allocated block and stored string.

### Source Code

```c
#include <stdio.h>
#define BLOCKS 3
#define SIZE 20

int main(){
    char buffer[BLOCKS][SIZE];
    int used[BLOCKS] = {0};
    int block = 0;

    printf("Enter string: ");
    fgets(buffer[block], SIZE, stdin);

    used[block] = 1;

    printf("Allocated Block: B%d\n", block + 1);
    printf("Stored String: %s", buffer[block]);

    return 0;
}
```
