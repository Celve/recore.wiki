# Scheduler

The scheduler that the OS adopts is a CFS scheduler. 

## Scheduling Strategy

The scheduler assigns each task a virtual runtime, which is the time that the task has been executed on the CPU. The scheduler always chooses the task with the smallest virtual runtime to run. Each task is assigned with a different time slice to run according to its niceness. 

## PELT

PELT is used to track the occupancy rate of the CPU in a period of time, which is used to measure the type of the task, whether it is an interactive task or a batch task. 

The scheduler will try its best to balance the load of different CPU.

## Context Switch

There is a switch thread for each CPU in the kernel. When the scheduling takes place, it first switch to the switch thread, which then switch to the task that the scheduler chooses.
