## Project-related concepts

1. Project
   1. Everything that takes place in the application happens within the context of a **project**.
   1. A **project** is basically a collection of **processes***.
   1. **Projects** are self-contained**.
   1. Only one **project** can be opened at a time.  
   \* Projects also contain some descriptive metadata and configuration  
   ** Projects actually share builtin **plugins**

1. Process
   1. Only one **process** can be the **active process** at a time.
   1. **Processes** are basically execution graphs where nodes represents **modules** and vertices represents the **flow** of **profiled musical structures**.
   1. **Processes** may contain **modules** consisting of other **processes** (**sub-process modules**), including itself.
   1. Interaction with **processes** is possible via two application **modes**: **edition** and **execution**.

1. Active process
   1. The vast majority of the possible **actions** are targetting the **active process**.
		
1. Mode
   1. **Modes** are states of the application that restrict which **actions** may be performed.
   1. The application is only in one **mode** at a time.

1. Actions
   1. Everything that interacts with the **project** is an **action**.
   1. Most **actions** can be undone and redone.
   1. There are two ways of performing an **action**: using the GUI or using the SCLI (Stretto Command Line Interface).
   
1. Edition
   1. **Edition** is a non-interactive **mode**.
   1. It mainly allows actions that modifies the **active process**.
   1. Most **actions** happen within the **edition mode**.
 
1. Execution
   1. **Execution** is an real-time interactive **mode**.
   1. Compared to **edition mode**, it doesn't allow many **actions**.
   1. **Execution** basically consist of executing the **active process**.
  
1. Module
   1. **Modules** are represented by nodes in the execution graph of **processes**.
   1. There are different types of **modules**: **Input**, **Output**, **Transformation**, **Structural**, **Profile** and **Sub-process**.
   1. Apart from **sub-process modules**, **modules** are atomic in that they are unmodifiable building blocks of **processes**.
   1. **Modules** are either created from existing **processes** or loaded from **plugins**.
   
1. Plugin
   1. **Plugins** are named collections of **modules**.
   1. They are either shipped with Stretto (builtin) or developed by third-parties.
   1. They are located in the installation directory.

   
## Musical data-related concepts
 
 
   

   Super-piece structural level
   Sub-piece structural level
   
   
    Input Modules

    Output Modules

    Transformation Modules

    Structure Modules

    Profile Modules

    Sub-process Modules

    MIDI file

    Profiled Musical Structures

