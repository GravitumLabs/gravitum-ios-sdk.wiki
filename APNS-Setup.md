### **Push Notifications**

Analytics Init method automaticaly registering with Apple Push Notification service(APNs), if you will turn them on with method *useNotifications*:

```ruby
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

    // Turn ON push notifications
    [analytics useAnalytics : YES];   //or [[Analytics getAnalytics] useNotifications : YES];
    /////////////////////////////////////////////////////////////////////////////////
    [analytics Init]; //Launch analytics;

    return YES;
}

```

The next step will be send received from APNs yourDeviceToken. Also for analytics - listen for remote notifications. To implement this two steps copy code below and paste it to the *AppDelegate.m* script
