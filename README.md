# Philosophers

The dining philosophers problem, written twice in C: once with threads and mutexes, once with processes and semaphores. Both versions run the same simulation and follow the same rules, and neither ever deadlocks or lets a philosopher starve while food is available.

Built as the philosophers project of the 42 curriculum.

![Five philosophers around a round table, one fork between each pair](assets/table.png)

## The problem

Philosophers sit around a round table. There is one fork between each pair of neighbours, and a philosopher needs both forks to eat. They alternate between thinking, eating and sleeping. If a philosopher does not start eating within `time_to_die` milliseconds of their last meal, they die, and the simulation stops.

The hard part is not the simulation, it is the sharing: the forks are the only resource, every philosopher wants two, and a naive implementation deadlocks on the first round.

## Two implementations

| | `philo/` (mandatory) | `philo_bonus/` (bonus) |
| --- | --- | --- |
| One philosopher is | a thread | a process, created with `fork` |
| Forks are | one mutex per fork | one named semaphore counting all forks |
| Death detection | a monitor thread | the parent process watching its children |
| Shared state | mutexes around the meal count and last meal time | semaphores, plus the process exit status |
| Binary | `philo` | `philo_bonus` |

## Build and run

```bash
cd philo && make        # builds ./philo
cd philo_bonus && make  # builds ./philo_bonus
```

`make clean`, `make fclean` and `make re` work the same way in both directories. Both compile with `-Wall -Wextra -Werror -pthread`.

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

All times are in milliseconds. The fifth argument is optional: when it is given, the simulation stops once every philosopher has eaten that many times.

Examples:

```bash
./philo 5 800 200 200      # five philosophers, dies after 800 ms without eating
./philo 4 410 200 200      # tight timing that still works
./philo 5 800 200 200 7    # stops when everyone has eaten seven times
./philo 1 800 200 200      # one philosopher alone with one fork, dies
```

## Output

Each event is one line, with a timestamp in milliseconds since the start, the philosopher number, and the state:

```
0 1 has taken a fork
0 1 has taken a fork
0 1 is eating
0 5 has taken a fork
200 5 has taken a fork
200 5 is eating
200 1 is sleeping
400 4 has taken a fork
400 4 is eating
801 1 died
```

The format is fixed by the subject: `has taken a fork`, `is eating`, `is sleeping`, `is thinking`, `died`. A message is never printed twice for the same event, and nothing is printed after a philosopher dies.

## How it works

Mandatory version:

- one thread per philosopher, started with `pthread_create`
- one mutex per fork, so a fork can only be held by one philosopher at a time
- a mutex around each philosopher's last meal time, and another around the number of meals eaten
- a print mutex, so two messages never mix on the same line
- a monitor thread that checks every philosopher's last meal and reports a death, which sets a shared flag every thread reads to stop

The usual deadlock fix is applied: philosophers with an even number take their right fork first, the others take their left fork first, so no cycle of waiting can form.

Bonus version:

- one process per philosopher, created with `fork`
- four named semaphores: one for the forks, one for a death, one for the end of the simulation, one to let children start together
- each child runs the same eat, sleep, think loop and exits on its own
- the parent process waits on the death and finish semaphores, then kills the children and cleans up the semaphores

## Project structure

```
philosophers
├── philo
│   ├── includes/philo.h
│   └── src
│       ├── main.c           argument handling and startup
│       ├── parsing.c        validates and converts the arguments
│       ├── init.c           allocates philosophers, mutexes, threads
│       ├── routine.c        eat, sleep, think loop
│       ├── utils_routine.c  taking and releasing forks
│       ├── monitoring.c     death detection and end of simulation
│       ├── utils.c          timing and printing helpers
│       └── clean.c          frees everything and destroys the mutexes
└── philo_bonus
    ├── includes/philo_bonus.h
    └── src_bonus
        ├── main_bonus.c             argument handling and startup
        ├── parsing_bonus.c          validates and converts the arguments
        ├── init_bonus.c             creates the semaphores
        ├── child_process_bonus.c    the loop each child process runs
        ├── parent_process_bonus.c   waits for a death or for the end
        ├── utils_bonus.c            timing and printing helpers
        ├── error_bonus.c            argument and system error messages
        └── clean_bonus.c            closes and unlinks the semaphores
```

## Tests

Cases checked by hand:

| Command | Expected | Result |
| --- | --- | --- |
| `./philo 1 800 200 200` | the single philosopher dies | dies at 801 ms |
| `./philo 5 800 200 200` | everyone keeps eating | runs, no death |
| `./philo 4 410 200 200` | nobody dies, it keeps running | runs until stopped |
| `./philo 5 800 200 200 3` | everyone eats three times, then it stops | stops after the last meal |
| `./philo_bonus 5 800 200 200 3` | same as above, with processes | stops after the last meal |
| `./philo 0 800 200 200` | invalid argument | `Error`, exit code 1 |
| `./philo 5 abc 200 200` | invalid argument | `Error`, exit code 1 |
| `./philo` | missing arguments | `Error`, exit code 1 |

## Credits

Salim Berete ([@sberete](https://github.com/sberete)), alone on this project.

## Resources

- [Dining philosophers problem](https://en.wikipedia.org/wiki/Dining_philosophers_problem)
- POSIX threads and semaphores man pages (`pthread_create`, `pthread_mutex_init`, `sem_open`, `fork`)
