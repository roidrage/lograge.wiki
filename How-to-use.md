## How to Use

For Controllers
This is configured by the lograge initializer during the installation process

### Manual Usage
Include the loggable module in your class or module:
```ruby

include ::Logging::Loggable
```

#### Common Logs 
- The Log Type to use when no other specific type is available.

Example Usage
```ruby

# Set the msg and body for the log

data = { msg: 'Why this log happened', body: {a:1 , b: '2'} }

log = ::Logging::Log::Types::Common.new.log_template(data)
log_info(log)
```

#### Exception logs 
- The Log Type to use for prettier exception outputs.
- It has benefits like line number for stack traces and such.

Example Usage
```ruby

log = ::Logging::Log::Types::Exception.new.log_template(data)
log_error(log)
```

#### Available logging options
```ruby

log_debug(log)
log_info(log)
log_warn(log)
log_error(log)
log_fatal(log)
log_unknown(log)
```
