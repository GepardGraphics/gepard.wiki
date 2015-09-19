### File naming convention

`gepard-<spec-name>.h/cpp`

### Header and Source files

The `gepard-example.h`:

```c++
/* TODO: Include contents of ./LICENSE
 * and update the contributors.
 */

#ifndef GEPARD_EXAMPLE_H
#define GEPARD_EXAMPLE_H

...

#endif // GEPARD_EXAMPLE_H
```

The `gepard-example.cpp`:

```c++
/* TODO: Include contents of ./LICENSE
 * and update the contributors.
 */

#include "config.h"
#include "gepard-example.h"

#include "other-header.h"
#include <system-header.h>

```

### Class definitions

```c++

class FloatPoint {
public:
    FloatPoint(Float x, Float y)
        : x(x)
        , y(y)
    {}

    double modulus() const
    {
        return sqrt(x * x + y * y);
    }

    double length() const { return _length; }
    double area() const;

    double x;
    double y;

protected:
    double _length;

private:
    double _area;
};
```

### If conditional statements

In case of one line early return:

```c++
if (cond)
    return value;
// or
if (cond) {
    return value;
}
```

If there is an `else` case, then always use brackets (`{...}`):

```c++
if (cond) {
    ...
} else {
    ...
}
```
