The purpose of this document is to give the big picture of how Stretto might work, one concept at a time.

***
1. Projects
   1. Everything that takes place in the application happens within the context of a **project**.
   1. **Projects** are basically collections of **processes***.
   1. **Projects** are self-contained**.
   1. Only one **project** can be opened at a time.
   1. **Projects** may be saved on disk as single `*.strettoprj` files.
   1. `strettoprj` files actually consists of renamed zip archives containing a file directory tree.

      \* **Projects** also contain some descriptive meta data and configuration  
      ** **Projects** actually share **builtin plugins**
***
1. Processes
   1. Only one **process** can be active at a time.
   1. **Processes** are basically execution graphs where nodes represents **modules** and vertices represents the flow of **profiled musical structures**.
   1. **Processes** may contain **modules** consisting of other **processes** (**sub-process modules**), including itself.
   1. **Processes** are interacted with through two application **modes**: **edition** and **execution**.
***
1. Modes
   1. **Modes** are states of the application the restrict which **actions** may be performed.
   1. The application is only in one **mode** at a time.
***
1. Actions
   1. Everything that interacts with the state of the **project** is an **action**.
   1. Most **actions** can be undone and redone.
   1. There are two ways of performing an **action**: either use the GUI or use the **Stretto Command Line Interface**.
***
1. Edition
   1. **Edition** is a non-interactive *mode*.
   1. It mainly allows **actions** that modifies the current **process**.
***
1. Execution
   1. **Execution** is an real-time interactive *mode*.
   1. Compared to **edition** **mode**, it doesn't allow many **actions**.
   1. **Execution** is basically when the active **process* is being executed.
***
1. Modules
   1. **Modules** are represented by nodes in the execution graph of **processes**.
   1. There are different **types** of modules: **Input**, **Output**, **Transformation**, **Structural**, **Profile**, **Sub-process**.
   1. Apart from **Sub-process modules**, **modules** are atomic in that they cannot be edited.
   1. **Modules** are either created from **processes* or loaded from **plugins**.



1. Input Modules
1. Output Modules
1. Transformation Modules
1. Structure Modules
1. Profile Modules
1. Sub-process Modules
1. MIDI file
1. Profiled Musical Structures
1. plugins
1. Builtin plugins