### **SDK Import**

The starting point is to create the brand new Xcode application project. But since you are here, I think, you already have one. So, let's import the SDK's core library into the project. All the following instructions will be illustrated with the screenshots, it will not take much time.

**1.**  Drag and drop Library files to your project files, as in the picture below

![Drag_&_Drop.png](http://gravitum.com/images/github/IOS/2934060367-Drag_&_Drop.png)

**2.** Pop-up with options to add files will appear. Make sure, that in Destination the "Copy items if needed" box is checked.

![Copy_if_needed.png](http://gravitum.com/images/github/IOS/4190810772-Copy_if_needed.png) 

**3.** With library integrated, to make sure, that there are no problems - make a test build of the Application (cmd + B). There should be no errors.

![Test_build.png](http://gravitum.com/images/github/IOS/3116941360-Test_build.png)

## Programming guidelines ##
### SDK Initialization ###
Let's move to the actual programming and start with the SDK initialisation. To properly initialise Gravitum iOS SDK and the following code to the *didFinishLaunchingWithOptions* method of your *AppDelegate.m* class.

```ruby
#!Objective C

- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.

    Analytics * analytics = [[Analytics getAnalytics] initWithParameters:AppToken
                                                                AppSecret:AppSecret
                                                                 SenderId:SenderId];
    /////////////////////////////////////////////////////////////////////////////////
    // Optional
    [analytics SetUserId:   userID];
    [analytics SetUserName: userName;
    [analytics SetGender:   (Gender*)userGender];
    [analytics SetBirthday: userBirthDay 
                 monthBorn: userBirthMonth 
                  yearBorn: userBirthYear
    ];
    // Optional end
    /////////////////////////////////////////////////////////////////////////////////
    [analytics Init]; //Launch analytics;
    
    return YES;
}
```
*[analytics initWithParameters]* requires the following parameters:
- AppToken: Provided to you by Gravitum
- AppSecret:Provided to you by Gravitum 
- SenderID: Please use @"". This is in place for a future feature.

*[analytics Init]*  - This method, initializes Gravitum Analytics. Please do not forget to call this method.

**Important:** Let us briefly review the optional methods.

* The very first optional method is *SetUserId*. You may provide your own user id in certain cases (e.g. you want to use Google Play Services/Game Center player id as the unique user id for Gravitum service or you have your own web server with the custom player authentication), otherwise, it will be generated automatically. Just make sure, that the Id you provide will be unique for each user.

* To provide the user name use *SetUserName* method with the string name. Unlike the used Id, user name may not be unique. What name to provide is up to you without any restrictions.

* Last two *SetBirthday* and *SetGender* speak for themselves. Provide the user birthday via *System.DateTime* object and user gender via Gravitum.Analytics.Gender enum.

Now we are done with SDK initialization and are ready to setup events tracking.


**Important:** All the method calls between *[analytics initWithParameters]*  and *[analytics Init]* methods - are optional methods. Those methods used to set additional user metadata.

Now we have done with SDK initialisation and ready to go with the events tracking.

### Events Tracking ###
The simplest way to send events shown below. Use this method if you *don't* need to send the data with your event. When just the event Id will be enough for you. Take a look at the following code snippet

```ruby
#!Objective C

[[Analytics getAnalytics] SendEvent:@"First_Start"];
```
To send custom event with data *bundle* use following code sample. You can provide any event data you want as a NSDictionary or NSMutableDictionary. What data to send with analytics event depends on your game project.

```ruby
#!Objective C

    NSMutableDictionary<NSString*,NSObject*>* eventData = [[NSMutableDictionary<NSString*,NSObject*> alloc] init];
    [eventData setValue:@"Hello_data" forKey:@"custom_string_data"];
    [eventData setValue:[NSNumber numberWithInteger:10101] forKey:@"custom_int_data"];
    [[Analytics getAnalytics] SendEvent:@"sample_event" data:eventData];
```
One more specific Analytics avant type is *Purchase event*. The common approach is to track the In-App Purchases with such kind of events. So, send this event every success In-App Purchase. Provide the *product Id, price* and the *currency code* of the real In-App Purchase. All these events you will find in one place in Gravitum Dashboard. *Purchase event* use example is following

```ruby
#!Objective C

[[Analytics getAnalytics] SendMonetaryEvent:@"coins" price:0.99 currency:@"USD"];
```
## Session Tracking ##
The last but not least is session tracking feature of Gravitum Service. To setup tracking you have to add two method calls in the right places of your *AppDelegate.m* class. The first one is *[[Analytics getAnalytics] SessionStart];*. Add this method to *applicationDidBecomeActive* method as shown below.
```ruby
#!Objective C

- (void)applicationDidBecomeActive:(UIApplication *)application {
    [[Analytics getAnalytics] SessionStart];
}
```
*[[Analytics getAnalytics] SessionEnd];* method should be called from *applicationWillResignActive* method from you main activity.
```ruby
#!Objective C

- (void)applicationWillResignActive:(UIApplication *)application {
    [[Analytics getAnalytics] SessionEnd];
}
```
![SessionTracking.png](http://gravitum.com/images/github/IOS/2405111231-SessionTracking.png)
**Important:** You shouldn't send any event according to tracking session length. All the duration tracking events will be sent under the hood. Game session metrics you will find in your Gravitum Developer Dashboard. If you need more detailed information about each API, you can find all the SDK API References [here](https://github.com/GravitumLabs/gravitum-ios-sdk/wiki/API-Reference).


