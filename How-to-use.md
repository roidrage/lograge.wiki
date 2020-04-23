## How to Use

For Controllers
This is configured by the lograge initializer during the installation process

### Manual Usage
1. Include the loggable module in your class or module:
```ruby

include ::Logging::Loggable
```

2. Set your data object
```ruby

   data = {
        msg: 'HTTP Request with HttpParty',
        body: {
          method: 'GET',
          url: url,
          params: options
        }
      }
```