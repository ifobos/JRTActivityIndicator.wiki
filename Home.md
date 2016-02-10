# Welcome to the JRTActivityIndicator wiki!

JRTActivityIndicator, is a class that allows you to present a view that is an activity indicator.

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
