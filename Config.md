Smith requires some level of configuration and consequently requires a config file (`.smithrc` or `smithrc`). Smith tries to clever (you might argue too clever but this will probably be simplified in a future version) about finding the config. It searches in order:

`./.smithrc`
all parent directories up to `$HOME`
`$HOME/.smithrc`
`/etc/smithrc`
`/etc/smith/smithrc`

It has defaults which //should// be OK for development but will almost certainly require changing for production or testing.

The config is written using [toml](https://github.com/toml-lang/toml) and the full list of config parameters are shown below. I have included an example of a minimal config such that might be suitable for dev (if the defaults aren't appropriate).


In addition to the config the following parameters can be set using environment variables:

* SMITH_PID_DIRECTORY
* SMITH_CACHE_DIRECTORY
* SMITH_ACL_DIRECTORIES
* SMITH_AGENT_DIRECTORIES

The environment variables (in case it's not obvious) are the upper case version of the config parameter prefixed with `SMITH_`.


## Full example

```
[smith]
timeout = 8
namespace = "smith"

[agent]
monitor = false
singleton = true
metadata = ""
prefetch = 2

# Specify the VM that an agent should use.
[vm]
agent_default = "ruby"

[eventmachine]
epoll = true
kqueue = false

[agency]
# The the agency pid path. This can be overriden on the command line.
pid_directory = "/run/smith"
cache_directory = "/var/cache/smith"
agent_directories = "~/dev/ruby/smith2/agents"
acl_directories = "~/dev/ruby/acls"

# Change according to your local broker.
[amqp.broker]
host = "localhost"
port = 5672
user = "guest"
password = "guest"
vhost = "/"

[logging]
trace = true
level = "debug"

# Log pattern. Note you need to escape backslashes.
default_pattern = "%d [%5p] %7l - %34c:%-3L - %m\n"
default_date_pattern = "%Y/%m/%d %H:%M:%S.%3N"

# This can be either: stderr, stdout, file, rollingfile or syslog
[logging.appender]
type      = "stderr"

# filename = "/var/log/smith/smith.log"
# type      = "RollingFile"
# age       = "daily"
# keep      = 100

# type        syslog
# facility    128

# vim: ft=toml
```

## Concise Example
```
# Change according to your local broker.
[amqp.broker]
host = "localhost"
port = 5672
user = "dev"
password = "super secure dev password"
vhost = "/dev"
```
