# Implementing Distributed Task Scheduling with Shedlock in Spring

## What is Shedlock?

- Shedlock is a Java library that provides distributed locks for scheduled tasks.
- It ensures that only one instance of a scheduled task is executed at a time across multiple application instances.
- Shedlock accomplishes this by creating a lock in a shared resource, such as a database or Redis, and only allowing one
  instance to hold that lock at a time.


* **Primary Use**: Prevent concurrent task execution in distributed environments.
* **Supported Lock Providers**: Shedlock works with various lock providers, including databases (e.g., MySQL,
  PostgreSQL), Redis, and other distributed stores.

## Benefits of Using Shedlock:

* **Prevents Duplicate Execution:** Ensures that only one instance performs the task at a time.
* **Improves System Reliability:** Prevents issues caused by simultaneous executions.
* **Flexible Locking Options:** Supports different lock providers, allowing flexibility in locking mechanisms.
* **Fault Tolerance:** If an instance holding the lock fails, another instance can acquire the lock after it expires,
  ensuring continuity.
  Press enter or click to view image in full size

<img width="1051" height="637" alt="image" src="https://github.com/user-attachments/assets/bbca91c4-c50e-4f34-a600-5ed969ac020c" />


## Shedlock Table Structure and Configuration Columns

When using a database as a lock provider, Shedlock stores lock information in a specific table, which is used to manage
and track the status of locks. Here’s a breakdown of the key columns:

* **name**: Represents the unique name of the task. Each task has a unique identifier, which allows Shedlock to
  distinguish
  between different scheduled tasks. For example, "myTaskLock1".
* **lock_until**: The timestamp indicating the maximum time the task will remain locked. If the lock is not released by
  the
  instance holding it, other instances will be allowed to execute the task after this time. For example, "2024-11-10 12:
  30:00" (task is locked until this date and time).
* **locked_at**: Shows the exact time when the lock was acquired. This timestamp is used for debugging and tracking when
  the
  task was last executed. For example, "2024-11-10 12:00:00" (task was locked at this date and time)
* **locked_by**: Identifies the instance that holds the lock. Typically, this is the hostname or unique identifier of
  the
  application instance, which can be useful for tracking which server or instance executed the task. For example, "
  server-1"

```sql
CREATE TABLE shedlock (
    name VARCHAR(64) NOT NULL PRIMARY KEY,
    lock_until TIMESTAMP NOT NULL,
    locked_at TIMESTAMP NOT NULL,
    locked_by VARCHAR(255) NOT NULL
);
```

## Shedlock Configuration 

### Gradle Dependencies 

```gradle
    // shedlock
    implementation 'net.javacrumbs.shedlock:shedlock-spring:6.10.0' // Use a recent version
    implementation 'net.javacrumbs.shedlock:shedlock-provider-jdbc-template:6.10.0' // Use a recent version

```

### Spring Configuration 

```java
@Configuration
@EnableScheduling
@EnableSchedulerLock(defaultLockAtMostFor = "10m") // Default lock duration
@RequiredArgsConstructor
public class ShedLockConfig {

    private final Environment environment;

    @Bean
    public LockProvider lockProvider(DataSource dataSource) {
        return new JdbcTemplateLockProvider(dataSource);
    }
}
```

### Service Configuration 

```java
@Service
@Slf4j
public class ScheduleService {

    @Scheduled(fixedRate = 5000)// Runs every 5 seconds
    @SchedulerLock(name = "scheduleNotificationTask", lockAtMostFor = "1m", lockAtLeastFor = "1m")
    public void scheduleNotification() {
        log.info("Sending Notification at " + LocalDateTime.now());

    }
}

```
