Welcome to the SFND_Lidar_Obstacle_Detection wiki!

30/11/2019: Project ready to submit to Udacity. 
Potential improvements for future work:
- Play with CLI arguments to evaluate the execution time behavior with different parameters. Example in: https://gist.github.com/roman-smirnov/7614a6fc971f006642735f93fda71372
- Use the profiling tool within VS Code to identify the functions that are taking most of the execution time (e.g. are less efficiently implemented).
- Use Valgrind tool within VS Code to explore the memory usage of the project and make sure there is no memory leaks, nor unnecessary increase of the memory usage due to bad declarations and/or release.
- Use Eigen to achieve more efficient implementation of Ransac function. However, understand why the 'dot' function of Eigen is taking so much time (even more than naive line by line implementation of vector 'dot' multiplication). Example of Eigen magic in: https://gist.github.com/roman-smirnov/469696c0b117178611663a08f23fa92a
- Find the minimum oriented bounding box using the principal components analysis: 
http://codextechnicanum.blogspot.com/2015/04/find-minimum-oriented-bounding-box-of.html
https://en.wikipedia.org/wiki/Principal_component_analysis
