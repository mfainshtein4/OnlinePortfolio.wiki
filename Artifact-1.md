Creating a BoxBlur using the opencv on c++.
This project works be receiving an image through the command line and the application iterates through the image going through each pixel.

[[https://github.com/mfainshtein4/OnlinePortfolio/blob/master/main.png]]

This iteration calls my FindNeighbour function that modifies the value of the pixel sent into it. This is done by getting the average of the neighbors surrounding the pixel and then returning the 3 colour scales to the main which then set the pixel to the average colour values that were returned.

[[https://github.com/mfainshtein4/OnlinePortfolio/blob/master/findNeighbor.png]]

This results in the following.

[[https://github.com/mfainshtein4/OnlinePortfolio/blob/master/result.png]]