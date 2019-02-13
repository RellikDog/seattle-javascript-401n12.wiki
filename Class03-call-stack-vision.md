While I was reading through the burger example in chapter 2 of the ydkjs series on call backs and the sequential brain I had another way of visualizing it come into my imagination.  Consider if having multiple promises would be like coming home from work being running the program. Tending to your immediate necessities would be running the call stack but then the event loop would be doing something that takes longer, say, sitting down with your family to simultaneously put together several different puzzles.

In this example each puzzle represents a separate Promise object.  And because of the multiple threads of your family they are getting put together at the same time but at different speeds.  In this scenario the puzzle pieces would be like bits of data and your family would be like your processor.

  
