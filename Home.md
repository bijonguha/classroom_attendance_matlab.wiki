<h1> Classroom Attendance System | Lusip'14 </h1>

<h2> Image Pre-Processing </h2>
<h3> Noise Removal - Median Filter </h3>
<p>The median filter is a nonlinear digital filtering technique, often used to remove noise from an image or signal. Such noise reduction is a typical pre-processing step to improve the results of later processing (for example, edge detection on an image). Median filtering is very widely used in digital image processing because, under certain conditions, it preserves edges while removing noise (but see discussion below), also having applications in signal processing.<a href="https://en.wikipedia.org/wiki/Median_filter">Source : Wiki </a></p>

<h2> Looking for changes in room </h2>
<h3> Image Differencing approach <h3>
<h4> Image differencing  <h4>
<p>Image differencing is an image processing technique used to determine changes between images. The difference between two images is calculated by finding the difference between each pixel in each image, and generating an image based on the result. For this technique to work, the two images must first be aligned so that corresponding points coincide, and their photometric values must be made compatible, either by careful calibration, or by post-processing (using color mapping). The complexity of the pre-processing needed before differencing varies with the type of image.<a href="https://en.wikipedia.org/wiki/Image_differencing">Source : Wiki </a></p>

<h3> Focusing on area where changes actually happened </h3>
<h4> Image thresholding using OTSU's method</h4>
<p>In computer vision and image processing, Otsu's method, named after Nobuyuki Otsu (大津展之 Ōtsu Nobuyuki), is used to automatically perform clustering-based image thresholding,[1] or, the reduction of a graylevel image to a binary image. The algorithm assumes that the image contains two classes of pixels following bi-modal histogram (foreground pixels and background pixels), it then calculates the optimum threshold separating the two classes so that their combined spread (intra-class variance) is minimal, or equivalently (because the sum of pairwise squared distances is constant), so that their inter-class variance is maximal.[2] Consequently, Otsu's method is roughly a one-dimensional, discrete analog of Fisher's Discriminant Analysis. Otsu's method is also directly related to the Jenks optimization method.<a href="https://en.wikipedia.org/wiki/Otsu%27s_method"></p>
