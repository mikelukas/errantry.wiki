# Development Roadmap

### v0.12.0
    - Switch to using ncurses (Mac) & PDcurses (Windows) for display, try to statically-link
    - Display improvements:
        - clear console every move so it looks like map is refreshing rather than being left in scrollback
    - Control improvements - use arrow keys to move instead of entering coordinates
    - Remove need to enter a 'x' character to continue in certain sections
    - Make 'path' terrain on map ignore encounters

### v0.13.0
    - Balance player, monster, equipment, spell, and status effect attributes

### v0.14.0
    - Polish:
        - Add new message if you died vs quit
        - Colored terrain
        - Water and mountains impassable
        - Improve battle damage calculation
            - Mix in some random element
            - Take speed difference into account to create a chance that the player/monster attack will miss?
        - Build process improvements:
            - Improve referencing dat files so that no special debug configuration necessary in build environments
            - Change to standard make file project on non-Windows?

### v1.0.0
    - Cleanups:
        - Rename methods for clarity (e.g. Validate methods to ValidateResponse, and TestChoice to HandleMenu
        - GetEnemy
            - should return a reference to the monster it chooses, rather take a reference to the gamestate and fill it in that it fills.
            - should not set the state to battle, Move should if GetEnemy returns a monster, since it sets state in other cases
            - Don't use hard-coded ranges for rand monster in difficulty regions - this makes it so a fixed number of monsters is expected
        - Change comment style (postcondition stuff)
        - Remove AP comp sci-related comments from source files
    - Bug Fixes
        - Entering a character at a menu causes infinite loop
        - Can run from a boss fight, but original design was not supposed to allow this.  Seems unfair though to not be able to run when beating boss is dependent on stats#