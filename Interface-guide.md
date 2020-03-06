**MemoryMonitor interface**

![interface](https://user-images.githubusercontent.com/35936107/65811940-cd903680-e1c8-11e9-9de0-00cf82c23db3.png)

**Elements of the interface**

-   *Control panel* contains buttons to work with devices, collect data
    and show graphics. Control panel is presented on a right side of
    the screen.

    Elements of the control panel:

    -   *Devices button* opens a dialog to choose a working device from
        the list of all devices connected to the PC. All further
        actions will affect only the chosen device. Device dialog is
        automatically opened when MemoryMonitor launches.
        ![image](https://user-images.githubusercontent.com/35936107/65811976-3e375300-e1c9-11e9-90b1-ef4ea2186d2d.png)

    -   *Show pids button* opens a dialog that allows a user to choose
        several PID’s from list of all PID’s currently running on a
        device. Chosen PIDs will be available in Active PIDs widget on
        the left.

        ![image](https://user-images.githubusercontent.com/35936107/65811977-498a7e80-e1c9-11e9-935a-f2580081aaae.png)
       
    -   *Collect data button* opens a dialog window asking a user to
        enter two parameters: the time between iterations of data
        collecting and the total time of work. Based on these
        parameters, MemoryMonitior will collect data from the device
        about PIDs from ActivePids widget and plot several graphics,
        they will be shown in the middle of the screen in offset and
        info widgets. For example, if the time between iterations is 3
        seconds and the total time is 5 seconds, data will be
        collected 2 times and two pairs of data graphics will be
        plotted. If PID didn't change color after plotting and stayed white, than an error occured: PID was 
        either anavalible or stopped during data collecting. 

        ![image](https://user-images.githubusercontent.com/35936107/65811985-79d21d00-e1c9-11e9-8353-a7257e112f06.png)

    -   *Play button* shows all iterations graphs one-by-one with 0.5
        seconds interval.

        ![image](https://user-images.githubusercontent.com/35936107/65811990-8c4c5680-e1c9-11e9-904f-7f94e8baff5e.png)

    -   *Prev button* shows the previous iteration graph

    -   *Next button* shows the next iteration graph

-   *Active pids panel* contains information about each PID that was
    chosen by opening “Show pids” or “Show CGroups” window.

    Actions with this panel:

    ![image](https://user-images.githubusercontent.com/35936107/65812005-b4d45080-e1c9-11e9-97eb-c027f109eea5.png)

    -   By *right-clicking a PID* user can call context menu with two
        options:

        -   *Show full information about PID* action opens a table with
            information about each page of the process. The page
            contains offset and flags: present, shared, anon.

            ![image](https://user-images.githubusercontent.com/35936107/65814271-40f57080-e1e8-11e9-99da-f11a854ee954.png)

        -   *Change PID color* action opens a window to choose a new
            color to show this process, and refresh all graphs. If too
            many processes have the same or similar colors, it can be
            hard to understand data, so the changing color of the PID
            might help.

            ![image](https://user-images.githubusercontent.com/35936107/65814201-67ff7280-e1e7-11e9-90e4-05a1427643e0.png)

    -   Each PID can be *checked or unchecked*. When “highlight” button
        is clicked, checked PIDs will be more bright and unchecked
        PIDs will be dim. It can be used to see chosen PIDs in front
        of all others.

    -   *Refresh color button* action can change all colors on the plot
        those are similar. All colors will be re-generated on a new
        canvas.

-   Every page of a process is plotted on an *offset graph*. The page
    contains an offset field. Offset is the “number” of a page in RAM.
    So, if an upper left corner of the plot is 0 and lower right is
    maximum page number (the “last” page in RAM), than each dot on a
    canvas could be connected with a page in memory. Then a user scan
    pages of a process (collect data button) and color dots connected
    with the pages of the PID with the color of a PID, color is taken
    from a table in ActivePids widget. Offset graph is divided into
    two parts: present and swapped. Both swapped and present pages
    will be plotted on one graph. Swapped pages will be plotted under
    the black line.

    ![image](https://user-images.githubusercontent.com/35936107/65814050-b01d9580-e1e5-11e9-9c91-6af6dd136375.png)

-   *Info widget* contains two graphs for each PID in active PIDs:
 
    ![image](https://user-images.githubusercontent.com/35936107/65814060-cc213700-e1e5-11e9-9d59-52fe12a8c6de.png)


    -   *Swapped-present-dirty graph* shows the percentage of swapped,
        present and dirty pages (each page is either swapped, present
        or dirty).

    -   *Shared-anon graph* shows the percentage of anon and shared
        pages (each page is either shared or anon).

-   *PID’s menu* contains options to work with PIDs. It currently has
    two options:

    -   *Show CGroup tree* option shows a widget that contains all
        CGroups on the device. User can choose a control group and see
        a tree of dependencies related to this group, a user also can
        choose some PIDs in a group to make them active.

        ![image](https://user-images.githubusercontent.com/35936107/65814089-34701880-e1e6-11e9-9018-183d1f734e84.png)

    -   *Iterations* option opens a table with information about
        previous iterations of data collecting. It has three columns:
        the beginning of the iteration, the end of the iteration and
        the duration of iteration.

**Other User Interactions:**

-   All plotted graphics can be found in the resources folder in .png
    format.

