Module GUI
==========

Functions
---------

`serial_ports()`
:   Finds all the port in use and returns it as a list. Returns ["None"] if no port is available
    
    Returns:
    List of all available ports

Classes
-------

`FiberTower()`
:   Object encompassing all the functions for the fiber tower's control and graphical interface.
    Automatically starts when an instance of this object is created
    
    Creates the GUI, initializes the serial communication then starts the main loop

    ### Methods

    `checkSerialPort(self)`
    :   Check serial input from the arduino and put the value back into the corresponding label. 
        String arriving from the arduino has the format "value1, value2, etc"

    `check_ports(self)`
    :   Updates the connection drop menu with available ports

    `close_window(self)`
    :   Close serial communication when the window is closed

    `createGui(self)`
    :   Creates the Graphical User Interface
        
        Buttons:
        
        Preform motor
            -Arrow up: Raises preform
            -Arrow down: Lowers preform
            -Stop: Stops preform motor
        
        Capstan motor
            -Start: Turns the capstan wheels
            -Stop: Stops the capstan wheels
        
        Spool motor
            -Start: Turns the spool and pulls the fiber
            -Stop: Stops the spool
            -Reverse: Reverses the direction of the spool
        
        Connection
            -Drop-down menu: Select the port to connect
            -Reconnect: Tries connecting to the selected port
            -Check Ports: Refreshes the available ports menu
        
        Parameters
            Text box: Type the desired diameter to send (WIP)
            Send: Send the contents of the text box to the arduino

    `initialization(self, commPort)`
    :   Initializes the serial communication. If no comm port is available, sends the tower in the reconnection loop

    `port_write(self, command)`
    :   Checks if the arduino is connected then sends the command trough the serial port
        Instruction dictionnary for serial communication:
        s start capstan
        a stop capstan
        t preform up
        b preform down
        k stop preform
        w start spool
        q stop spool
        r run spool in reverse

    `program_loop(self)`
    :   Executes the main program loop when called

    `reconnect(self)`
    :   Tries to reconnect to the arduino when the Reconnect button is pressed

    `reconnection_loop(self)`
    :   Executes a secondary loop while the program waits to be reconnected

    `record_diameter(self)`
    :   Starts the recording of the fiber's diameter, as well as the motor speed and time

    `send_diameter(self)`
    :   Send the desired diameter

