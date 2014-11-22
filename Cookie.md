This library offers some functions for using persistent variables.

**Requirements**  
TextLib as TextLib and my [Time-Library](https://github.com/PRGfx/mQscripts/wiki/Time)  

**File**  
Cookie.Script.txt

## Usage
### Setting a Cookie
The function *Cookie* expects a Text identifier, a value of type Text, Integer, Real, Vec2, Vec3 or Boolean and an Integer timestamp as timeout.
```javascript
Cookie("foo", "bar", Time_Timestamp() + 60 * 24);
```
This sets the cookie "foo" with value "bar" for the next 24 hours.  
Alternatively you could set the timeout to a certain date with [Time_Timestamp(year, month, day, hour, minute, second)](https://github.com/PRGfx/mQscripts/wiki/Time).

If you set the timeout to 0, the cookie will only be available during this session, meaning it is invalid for the next start of ManiaPlanet, but valid until then.

### Getting a Cookie Value
With `Boolean Cookie_Exists("foo")` you can check if the requested cookie is set.  
You can basically use `Cookie("foo");` to get a Text representation of your stored value, or you can use one of the following functions according to your needs:
- CookieT (Text)
- CookieR (Real)
- CookieI (Integer)
- CookieB (Boolean)
- CookieI3 (Int3)
- CookieV3 (Vec3)
Using these functions will give you warning if the requested type does not match the stored type.

### Deleting a Cookie
Simply use a negative timeout value in the store cookie method.

### Loglevel
Before executing your functions you can set the log level with
```javascript
Cookie_LogLevel = COOKIE_LOGLEVEL_WARN;
```
You can use the constants COOKIE_LOGLEVEL_ERROR < COOKIE_LOGLEVEL_WARN < COOKIE_LOGLEVEL_DEBUG. You could disable logging with the value -1.
