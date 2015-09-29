Rather than forcing each framework writer to implement their own logging system, in order to produce log files in the correct format, we instead provide a simple logging tool that relieves them of most of this burden.

In the sake of simplicity and maintainability, this logging tool is written in Python, but can be accessed through an API in a number of major languages (integrating languages is easy).

Through calls to the API, the framework can provide the tool with the information necessary to write to the log file. The logger transforms this information into the correct JSON fragment and appends it to the log file, removing the need to store the entire JSON file in memory.

## Example

```java

/**
 * Generate a new log file.
 * The API should take care of writing the correct meta and environment
 * information to the file.
 */

LogFile log_fh = new LogFile(log_fn);
log_fh.open();
...

// Perform the actual initialisation process in our code.
FrameworkPopulation population = initialise();

// Log the initialisation.
log_fh.begin("initialisation");
log_fh.write_individuals_to_property("population" population.individuals);
log_fh.end("initialisation");

...
log_fh.close()
```