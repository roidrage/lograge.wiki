## How to Use

For Controllers
This is configured by the lograge initializer during the installation process

### Manual Usage
1. Include the loggable module in your class or module:
```ruby

include ::Logging::Loggable
```

2. Log options
* Common Logs - The Log Type to use when no other specific type is available.

Usage
```ruby

include ::Logging::Loggable

 data = {
        msg: 'HTTP Request with HttpParty',
        body: {
          method: 'GET',
          url: url,
          params: options
        }
      }
log = ::Logging::Log::Types::Common.new.log_template(data)
log_info(log)
```

