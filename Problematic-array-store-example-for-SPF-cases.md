Here's an example that has a problem for an array store. The `arrayLoad1` method is called with a concrete `null` array reference with fresh symbolic variables for `index0` and `length`. The problem, as of now, is that we explore 3 choices apart from the static choice. 

```Java
    public boolean arrayLoad1(int x[], int index0, int length) {
        int temp = 1;
        boolean bug = false;
        for (int index = 0; index < 2; index++) {
            if (index0 == 1) {
                x[index] = length;
            }
        }
        return bug;
    }
```

Here's the  log file: 