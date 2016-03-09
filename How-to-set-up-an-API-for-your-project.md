This how-to uses [midb v2.0.0](https://github.com/unrar/midb/releases/tag/v2.0.0). Wondering how the heck you should use MIDB to set up a quick API for your project? This is how.

## Setting up your environment
For this guide, we're assuming you have a local MySQL database named `enterprise`, with two tables: `customers`, a row of which would look like this `(id: 1, customer_name: "John", customer_age: 30)`; and an `orders` table which looks like this `(id: 1, customer_id: 1, product: "Jacket", price: 30)`. We're working locally, so the server is `localhost`, the username `api` and the password `api`. 

Say you want your api to run on localhost, and to be somewhat like this: `http://localhost/customers/1` => `{1: {name: "John", age: 30}}` and `http://localhost/orders/1` => `{1: {product: "Jacket", price: 30, customer: "John"}}`.

Alright, challenge accepted! First off, you need to have ruby and rubygems installed. Then, you need to install midb:

    $ gem install midb

After installing midb and some (few) dependencies, you're ready to go. Get into whatever directory you want to run your API and run this command to create all the files that midb needs:

    $ midb bootstrap

Finally, you need to set up some configuration to let midb connect to your database.

    $ midb set db:host localhost
    $ midb set db:user api
    $ midb set db:password api
    $ midb set db:engine mysql

And you might want to change the default **private** API key:

    $ midb set api:key my-enterprise-is-top-secret

But, do you really want to let anyone send a GET request to your enterprise's API? You can set the privacy of each method (by default, POST, PUT and DELETE methods are private):

    $ midb set privacy:get true

If you want people to only be able to run GET requests, you can set a different API key for this method, so you don't have to give out your actual key:

    $ midb set api:getkey im-only-a-getter

All set, then!

## Creating the JSON schemes
Now you just need to create a few JSON files that tell MIDB how the hell the API should behave. Each json file under the `./json` directory represents an endpoint. The thing is that you want to specify which fields the API should retrieve and how it should name them. This scheme has to be under an `"id"` tree.

For this example, you'd just need to write this couple of JSON files.

`customers.json`

```json
{
  "id":
  {
    "name": "customers/customer_name",
    "age": "customers/customer_age"
  }
}
```
`orders.json`

```json
{
  "id":
  {
    "product": "orders/product",
    "price": "orders/price",
    "customer": "customers/customer_name/id->customer_id"
  }
}
```

It's quite simple, isn't it? But oh, wait, what's that `customers/customer_name/id->customer_id` witchery? It's a **relation**. What you're telling MIDB with this is that, when asked for the "customer" field of an "order", it looks into the "customer_name" field of the "customers" table for the row whose "id" matches "customer_id". You can sort of do this with SQL relations, but isn't this simpler?

## Running your server
That's all you have to do on the server side! All what's left is to start the server. Say you want it on the 8083 port because 8081 is too mainstream for your enterprise:

    $ midb start db:enterprise port:8083

And it's listening!

## Try it
You're technically done, but you of course want to test your new shining API! You can write a ruby client in a few steps. We'll probably include a built-in client library in further releases, but it's not a priority because there are a lot of gems that do this already - I'll be using `httpclient`.

Here's a simple client that retrieves all the entries, then retrieves one, then inserts one, then edits it and finally deletes it (pretty much what the rspec test does):

```ruby
require 'httpclient'
require 'hmac-sha1'
require 'base64'
require 'cgi'
require 'uri'

# See "Authentication" in the wiki to learn more about this
def create_header(body, get=false)
  unless get
    key = "my-enterprise-is-top-secret" ## Our API key!
  else
    key = "im-only-a-getter" # Different key for GET requests
  end  
  signature = URI.encode_www_form(body) # Turns the POST params into an encoded query string
  hmac = HMAC::SHA1.new(key)
  hmac.update(signature)
  {"Authentication" =>"hmac " + CGI.escape(Base64.encode64("#{hmac.digest}"))}
end

c = HTTPClient.new

# Get all of the entries
gheader = create_header("customers", true)
puts c.get("http://localhost:8083/customers", body="customers", header=gheader).body

# Get one order
gheader2 = create_header("orders", true)
puts c.get("http://localhost:8083/orders/1", body="customers", header=gheader2).body

# Insert a new order
body = {"product" => "Chair", "price" => 13, "customer" => "John"}
header = create_header(body)
res = c.post("http://localhost:8083/orders/", body=body, header=header)
puts res.body

# Alter the price
body = {"price" => 15}
header = create_header(body)
res = c.put("http://localhost:8083/orders/2/", body=body, header=header)
puts res.body

# Remove the order because it's too expensive
header = create_header("orders")
puts c.delete("http://localhost:8083/orders/2", body="orders", header=header).body
```
For more details about authentication, see [[Authentication]]!

## Coming soon!
When v2.0.0 is released, we'll add a guide on how to customize this API. What if you want the price to be displayed like `{"price": "$13"}` rather than `{"price": 13}`? **Hooks, mate**! (hint: a soon-to-come `MIDB::API::Hooks.field_format(field_name)` hook)