The "Display only Mode" is a feature that allows you to hide everything, that don't match a specific Filter.

## How to Access?

If you open the "Filter"-Menu (The FF.net Menu, that allows you to configure your Filter-Settings. Not my Filter Menu), there will be a new DropDown-Menu.

You can find it in the last line of the first Block. It's normal Text is `Display: Everything`.

In there, you'll see every Filter you've created. After selecting a Filter, everything that don't match this Filter is hidden.


## Problems

There is a uncommon problem, that causes people to get stuck in the "Display only Mode".
There are two ways to solve this:
  1. **Close your Browser and wait.**

     I save the Data for this command in a temporary memory. So it should vanish at given time.
  2. **Clear Browser Memory.**

     This may not work, but you can delete the Browser Memory. (The same Menu to delete your History)
     Because every Browser has a different way in doing that, i can't give you better instructions.
  3. **[Advanced Users] Execute the Command `delete sessionStorage['ffnet-dataStore']`**

     You can do that, by pressing F12 on the FF.net page.
     This should open a new Window. In there, press the button named `Console`.
     This should allow you to insert JavaScript.
     If this command was successfull, you will get the answer **true**.
     Reload your Browser and everything should be back to normal.