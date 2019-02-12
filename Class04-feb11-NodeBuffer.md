     Node buffer is a mechanic that allows node to store data that it's not ready to use yet.  This is done by sectioning off bytes of space in your computers RAM for node to save binary data in.  The act of placing data into and taking it out of the buffer is called streaming data.

     Reading about the buffer makes me think that being able to properly invoke promises will be necessary to accurately manipulating the buffer. Did I mention you can use nodeJS to manipulate and even generate your own buffers?  An example of a time when you might need a buffer would be if you returned a massive amount of data from an API and you needed to store it while your app normalized the data and stored it in your own database.

Buffer is a keyword that can be called in JS to access the node buffer.
     const variableName = Buffer.alloc(255);
The above code will create a buffer zone that can be accessed by calling "variableName" that is 255 bytes large.  

         