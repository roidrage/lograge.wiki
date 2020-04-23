## How to Use

For Controllers
This is configured by the lograge initializer during the installation process

### Manual Usage
1. Include the loggable module in your class or module:
```ruby

include ::Logging::Loggable
```

2. Logging options
* #### Common Logs 
- The Log Type to use when no other specific type is available.

Usage
```ruby

include ::Logging::Loggable

# Set the msg and body for the log

data = { msg: 'Message',body: 'Body'}

log = ::Logging::Log::Types::Common.new.log_template(data)
log_info(log)
```
* #### Exception logs 
- The Log Type to use for prettier exception outputs.
- It has benefits like line number for stack traces and such.

