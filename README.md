# Philosophers

A 42 school project implementing the classic dining philosophers problem, simulating concurrent processes sharing limited resources without running into deadlocks or race conditions. Includes both a thread-based (mandatory) and a process-based (bonus) implementation.

## The problem

A number of philosophers sit at a round table with one fork between each pair. Each philosopher alternates between thinking, eating and sleeping, needing both adjacent forks to eat. The simulation must avoid deadlocks, prevent philosophers from starving, and stop as soon as one philosopher dies from starvation.

## Mandatory part (`philo`)

Uses one thread per philosopher and a mutex per fork to manage exclusive access to shared resources.

```bash
cd philo
make        # builds philo
make clean  # removes object files
make fclean # also removes the executable
make re     # rebuilds everything
```

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

## Bonus part (`philo_bonus`)

Uses one process per philosopher (via `fork`) instead of threads, with named semaphores to handle forks, death detection and synchronization between processes.

```bash
cd philo_bonus
make        # builds philo_bonus
make clean
make fclean
make re
```

```bash
./philo_bonus number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

## Constraints

- Follows the 42 Norm
- Compiles without errors or warnings (`-Wall -Wextra -Werror`)
- Mandatory part uses `pthread` mutexes; bonus part uses processes and semaphores
