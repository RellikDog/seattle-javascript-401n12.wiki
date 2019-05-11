**Why create Redux?**
Redux was initially created to solve the problem of mixing mutation and synchronicity.  More specifically, React takes away our responsibility in when things happen and direct dom manipulation.  Redux was created to make React more predictable and to give back just a little more control to developers.

**Three principals of Redux**  
The three principals of Redux are to operate on a single source of truth, that the state is read only, and that changes to the state are made with pure functions.  A single source of truth is the practice of having one state for the entire application and passing arguments to components as props.  The state being read only except for with the use of pure functions helps Redux manage the problems of unpredictable async interactions.  

    
