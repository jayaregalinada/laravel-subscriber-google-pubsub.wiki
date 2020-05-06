> Documentation on you how to make a subscriber. Since Subscriber is almost like the [Laravel's Event](https://laravel.com/docs/7.x/events) & [Defining Listeners](https://laravel.com/docs/7.x/events#defining-listeners).

### Create Subscriber Class
Create and extend your Subscriber class with `Jag\Subscriber\GooglePubSub\AbstractSubscriber`. You may add Subscriber class in any location you wanted, however, for consistency, I suggest to add it on `app/Subscribers` directory. 

```php
use Jag\Subscriber\GooglePubSub\AbstractSubscriber;

class YourSubscriberClass extends AbstractSubscriber
{
	public function handle(Message $message)
	{
		// Your actions here
	}
}
```

### Create a ServiceProvider
Create and extend the `Jag\Subscriber\GooglePubSub\Providers\SubscriberServiceProvider` to provide an easy way to add your subscriptions. Same as [Events](https://laravel.com/docs/7.x/events#registering-events-and-listeners), the `listen` property contains an array of all subscription name (keys) and their Subscriber (values).

```php
use Jag\Subscriber\GooglePubSub\Providers\SubscriberServiceProvider;

class YourServiceProvider extends SubscriberServiceProvider
{
...
protected $listen = [
	'subscription_name' => [
		App\Subscribers\YourSubscriberClass::class
	]
];
...
}
```

Include `YourServiceProvider` to the app, like on `config/app.php`

```php 
'providers' => [
	...
	App\Providers\YourServiceProvider::class
],
...
```