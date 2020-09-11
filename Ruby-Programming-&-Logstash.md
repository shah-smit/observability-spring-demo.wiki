Hi, In this Wiki I will walkthrough how a simple JSON payload can be used to build a WBSP format by performing simple data manipulation.

Given a JSON Payload:

```
{
   "customerid":"smit",
   "last_name":"shah",
   "age":10,
   "height":10,
   "weight":100,
   "automated_email":false,
   "header":{
      "endpoint":"/pay"
   },
   "transaction":{
      "amount":"100.50",
      "currency":"SGD"
   }
}
``` 

I will need to generate the below WBSP Format:

`124322234553        smit           1005000000000002`

Here is the logstash:

```ruby
filter {
  json {
    source => "message"
  }
  ruby {
    # Cancel 90% of events
    path => "/usr/local/etc/logstash/main.rb"
    script_params => {
      "percentage" => 0.9
    }
  }
  ruby {
    path => "/usr/local/etc/logstash/mask_compliance.rb"
  }
}
```

Using the logstash, I am calling a another Ruby file named `main.rb`

```ruby
require_relative 'HostCall10415'

def register(params)
    @drop_percentage = params["percentage"]
end

def filter(event)
    puts @drop_percentage
    header = event.get('header')
    puts header
    word = header['endpoint'].to_s
    
    if word.include? "pay"
        puts "in pay"
        m = HostCall10415.new_using_logstash(event)
        wbsp_format = m.build_wbsp
        puts wbsp_format
        event.set('wbsp_format', wbsp_format)
    end
    return [event]
end
```

In the above, I am simply checking the JSON contains a word `pay` if does go to another ruby file named `HostCall10415.rb`

```ruby
class HostCall10415  
	def self.new_using_logstash(event)  
		# Instance variables  
		customer_id = event.get('customerid')
		transaction = event.get('transaction')
		self.new(customer_id, transaction)
	end
	def initialize(customer_id, transaction)  
		# Instance variables  
		@customer_id = customer_id
		# transaction = event.get('transaction')
		@transaction_amount = transaction['amount']
		puts @transaction_amount
		@transaction_currency = transaction['currency']
		puts @transaction_currency
		@transaction_account = transaction['account']
		puts @transaction_account
	end
	def build_wbsp  
		customerId = @customer_id.ljust(15,' ')
		#smit
		puts customerId

		acccount = @transaction_account.ljust(20,' ')
		#smit
		puts acccount

		transactionAmount = build_amount()
		#1005000000000002
		puts transactionAmount
		#smit           1005000000000002
		return acccount + customerId + transactionAmount
	end 
	def build_amount
		string_amount = @transaction_amount
		puts string_amount #100.50

		splitted_amount = string_amount.split('.')
		puts splitted_amount 
		puts splitted_amount[0] #100
		puts splitted_amount[1] #50

		prefixed_amount = splitted_amount[0]
		puts prefixed_amount #100

		suffixed_amount = splitted_amount[1]
		puts suffixed_amount #50

		decimal_count = suffixed_amount.length
		puts decimal_count #2
		
		#1005000000000002
		string_build = string_amount.to_s.gsub('.','').ljust(15, '0') + decimal_count.to_s
		return string_build
	end
end
```

Added a enhanced feature to mask value if exists:

```ruby
def register(params)
end

def filter(event)
    transaction = event.get('transaction')
    account = transaction['account'].to_s
    puts account
    if(account != nil)
        last_four = account[-4..-1] || account
        puts last_four

        masked = "".ljust(account.length, '*') + last_four
        puts masked

        event.set(account, masked)
    end
    return [event]
end
```

In the above, there are few things happening, however at the end, method `build_wbsp` return a `wbsp` formatted string.


Additionally, all the above is attributed i.e. when the data goes to elastic search it will be indexed based on attribute names.

```ruby
{
             "height" => 10,
             "weight" => 100,
          "last_name" => "shah",
            "message" => "{\"customerid\":\"smit\",\"last_name\":\"shah\",\"age\":10,\"height\":10,\"weight\":100,\"automated_email\":false, \"header\": { \"endpoint\":\"/pay\"}, \"transaction\": { \"amount\":\"100.50\", \"currency\" : \"SGD\", \"account\": \"124322234553\"}}",
                "age" => 10,
        "transaction" => {
        "currency" => "SGD",
         "account" => "124322234553",
          "amount" => "100.50"
    },
         "customerid" => "smit",
             "header" => {
        "endpoint" => "/pay"
    },
       "124322234553" => "************4553",
         "@timestamp" => 2020-09-11T18:04:01.158Z,
        "wbsp_format" => "124322234553        smit           1005000000000002",
    "automated_email" => false,
           "@version" => "1"
}
```