# Welcome to the JRTActivityIndicator wiki!

JRTActivityIndicator, is a class that allows you to present a view that is an activity indicator.

**Example**
```objc
 JRTActivityIndicator *activityIndicator = [JRTActivityIndicator new];
 [activityIndicator show];
 ...
 [activityIndicator hide];
```
===
## Use

#### -show

```objc
- (void)show;
```
Presents the activity indicator with the default settings, this is animated in full screen with default message and activating network activity.

#### -showWithMessage:
```objc
- (void)showWithMessage:(NSString *)message;
```
Presents animated the activity indicator in full screen with custom message and activating network activity.

- **message** Text to be submitted in the activity indicator explaining the action that is taking place.

#### -showInView:animated:network:message:
```objc
- (void)showInView:(UIView *)view animated:(BOOL)animated network:(BOOL)network message:(NSString *)message;
```
Presents the activity indicator with custom parameters.
 
- **view** view containing the activity indicator.
- **animated** Boolean that determines whether the activity indicator is presented animated.
- **network** Boolean that determines whether the network activity indicator will be activated.
- **message** Text to be submitted in the activity indicator explaining the action that is taking place.

#### -hide
```objc
- (void)hide;
```
This method removes the indicator activity presented.

===

## Configuration

The class is ready to use with default settings, but you can configure a new view that is presented as indicator activity and can also set the display mode in the call to the methods of presentation.

### Custom View

To configure a custom view should create a subclass of UIView that conforms to **JRTActivityIndicatorViewProtocol**,  besides this subclass must correspond to a **nib** file from which the instance of the view will be charged.

#### JRTActivityIndicatorViewProtocol
```objc
@protocol JRTActivityIndicatorViewProtocol
- (void)setMessage:(NSString *)message;
@end
```
** -setMessage:** Method to get the text that appears within the activity indicator.

#### +setViewNibName:
```objc
+ (void)setViewNibName:(NSString *)nibName;
```
Method used to set the name of the nib that contains the view that will be presented as activity indicator
 
- **nibName** the name of the nib containing view will be presented as activity indicator, the nib should be in the main bundle.