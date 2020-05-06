> Documentation to register your subscribers class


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
		],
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