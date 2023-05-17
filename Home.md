Welcome to the Simple-Mouse-Auto-Clicker wiki!

This code defines a Python function called click_macro that performs a mouse click at specified (x, y) coordinates on the screen using the PyAutoGUI library. The function takes three parameters: x, y, and an optional duration parameter which defaults to 0.2 seconds. The duration parameter determines the time taken to move the mouse to the specified coordinates before clicking.

The script imports the required libraries (pyautogui and time), sets example coordinates (click_x and click_y), waits for 5 seconds using time.sleep(5), and then calls the click_macro function to move the mouse cursor to the specified coordinates (500, 500) and perform a left-click.