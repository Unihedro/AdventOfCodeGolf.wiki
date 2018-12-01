Welcome to the AdventOfCodeGolf wiki!

Let's golf [Advent of Code](https://adventofcode.com/)!

[Standard loopholes](https://codegolf.meta.stackexchange.com/q/1061) are forbidden. Languages made up specifically to solve the problems as a built in are forbidden.

**Day 1-A**: 4 bytes in [Gol><>][a] [Try it online!](https://tio.run/##VVdJjiQ3ELvXV4QEpND@AB/8ES@AAR/8f7QVJENZ0@iarlRKio1Bxvz57z9//P3fXz8/v//2V/r5SaV@0v6k9Unl85R@/uTzGeczsbr4TQtlnU35fPz5nDwHHqydw/ZJ83xrn6e9m8@@6gvnLTZaxa7OjcVka1y72Ft4oz/6ReeGcl5u2TwuNTy6SV@x7Ctwyi/yk@@R89t10PcgVrzv2np8wZ6nRg7i6PEjuQk454sdARXGUPxfXHbvhF90ISFpHiWuqvJ/yRWlvGPTjjQjIcYo2l2vWOgMubzvplaWu06/N8qTjHnzR/k3mc3Fdwveb52fdC/8VSEb7Qz4YLDv@fAI6o0XPqsuXfipMEM30wWKCROmQ4V5HXJayOHlRXX1F8xJF1Y6T13IZjgYPgMEREXmLQyg0HYXdrdn77lw7nR2vdko/SbCv5rOLSDT0WiqQ0CdGW1ES8Ej/i7BnCVhgrC4EGogQfX0E2rAimQ/B9gPHPfSVOa2wW7ly433ES3uK/juF7k/jNXU2/UsVc8xjaJxqnqt8w4zNCmr0qKhmJKo37gOwvIUMiZxuHnh4PX9rft6vUShkhEqRfWZ9JXgWKhxu21/OynSPRinmxso/gRgBrPf@W0yuVVcUgW8cemjIwFT7ZPp3dJ2I1D2y3HCd7SMxyjYW/QV69WiPqlfh5z7qpBjIDpmzks61S6@reGTBls8KHkhX0zWBhqGLGeuGtNVhMTgTxkkkioxEFRT1ss8/RI2nOgB8cR8p0YEGiHNDKbmKXTDjKJnuZMF/HJrkGi9id6HJyI7irzQKzjfz8GxhjdPE62zsG0jq8iH8J3VKFtE@gjOniqD0DjYTwAOiDmz3CdGg6A3mUWdSKZoNPMlNAxAWDZYGsITn7oCJsdm@UrtW2zUQokh9aQd0CCSBFAS2qLvxGYlP1B4n/aieYjDxMJx97htyNpCDQFeiVtj3Tet7le1JIoUccrH4BFC5jaGrBterlenQ3znddL30CHFVd4ZoGunMU67EvZILR@RjMphpOB2FSPNgAMjz@oj8RLFogne1CJVjQCd1zEYzbd2JCRcgmQ9aogV4AEm@FADK9LhRIJEHrJSR@3NMcwoY6hQvbgp1F3Kp7G8TU0nes@X4hOVwAIiwi@W1yXR0sOBFOKJVzLKGSCx67G/qQ6vvG6lb17u7gq6XOaZyMeIYQel6b/KxqZ50ecgxzhJvnc/4wtoPWCImEWjDg9yezR61naqB2vJjl1KP4PS8De@6LHctpV5grVEeKxx@eIyPocyUWZtsLebItoiai@hZlybSJKxCD3o/okJBYprMSnMq3sWcNZ95ZdBnHyDmUOQnF/6NhlLg0QFDbn@C7TkOMpyLe9BE4kYWEtT3SNwhPXxDpgX4SLf9VZTafMw0HQ6FZONZAlgZblsqdo6PECsJKURkz9KzbG8suUfAWPcWY31lisSyIcDAof6x76IYzAKSgpVzfuluYXBgsR/dobQ4NqygzU0DNXOylf1vlXPMYW6dw5r@erGcW/eEV9aHCIsyNZ8R7VHs@LJlN0pwjhjPWact6o3kzvuZo7abRMP9fPzPw "Gol><> – Try It Online")

    IEh+

I: Read number  
E: Skip if not End-Of-File  
h: Print number and halt  
+: Add top two numbers on stack

The Gol><> engine is a cycling box, so the pointer swims back in front after it goes out of bounds.

**Day 1-B**: 31 bytes in [Gol><>][a] [Try it online!](https://tio.run/##S8/PScsszvj/P6aoLsRKTdtKLTe9UC2j1lANyCoo4YoxDPd0NahR@/9f25wLiHSNuHSBpAkA "Gol><> – Try It Online")

    \r~T:&+:&mgq&h}1&:&mpt
    \1WIE0|&

1. Program hits mirrors and wraps to line 2.

2. Insert `1`, begin `W`hile loop which reads `I`nt values and if `E`OF inserts `0`. When the loop ends it is like this: `[1 n1 n2 n3 ... nlast 0]`. `&` Pop the 0 and store it into GLOBAL

3. Wrap around, hit the two mirrors to wrap to line 1. We are on line 1, `r`everse stack `[nlast ... n2 n1 1]`, `~` remove 1 at top, set `T`eleporter (equal to while loop but easier to explain), this is the final loop with `[nlast ... n2 n1]`. For convenience I will hide all values at `[nlast ... n2`, but they are there

4. (Repeat) Start of loop: `[... n]`, `:` copy top value, `&` takes GLOBAL, `+` adds them so now we have: `[... n n+&]`, `:&` copy it and store the copy to GLOBAL. `m` Insert -1, `g` gets a value in our codebox, but since we have a -1 which is outside the range of our code we can be sure that no values exist by default and we're using it as our infinitely sized array to look at what the command at `(n+&, -1)` is. Obviously this is 0 (for blank) at first. `q&h` where `q` skips the next two commands unless the top value is true.

Our stack is now `[... n]` again after `q` consumed the condition check and the remaining code is `}1&:&mpt`. `}` rotate the stack around so we can look at the next value next time, our stack is now `[n1 nlast ... n3 n2]`. `1&:&m` Puts in 1, GLOBAL and -1 into the top of the stack, `p` consumes them and puts 1 in `(GLOBAL, -1)` so the next time we look at this we will get 1 (instead of blank). `t` Jump back to teleporter. Eventually we will look up a position of the codebox that is set at `(n+&, -1)`, which executes `&h` - take and print GLOBAL, then halt


[a]:https://github.com/Sp3000/Golfish/blob/master/src/doc.txt