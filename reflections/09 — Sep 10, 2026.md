# Lecture 09 — Sep 10, 2026

## Reflection Journal

This lecture focused on the transition from Computer Graphics to Digital Image Processing and introduced several concepts related to image storage, video streaming, rendering, and Java graphics frameworks. It helped me understand how images are processed and stored, how streaming quality depends on network consistency, and how different rendering approaches affect application performance. We also discussed SVG, object storage, AWT, and the planning of our group project.

---

## 01 — Transition from Computer Graphics to Image Processing

- Computer Graphics focuses on **generating images using code**, while Digital Image Processing focuses on working with images that already exist.
- Computer Graphics involves creating visual objects, shapes, and scenes through programming.
- Image Processing involves analysing, modifying, and extracting meaningful information from existing images.
- This represents a transition from creating images to processing and improving them.
- Understanding this distinction helped me recognise the different purposes of both fields.

## 02 — Core Java Volume II

- Core Java Volume II covers more advanced Java concepts beyond the fundamentals introduced in Volume I.
- Important topics covered include:
  - **Streams** – Working with data and input/output operations.
  - **Networking** – Enabling communication between computers and applications.
  - **Database Connectivity** – Connecting Java applications to databases.
  - **Concurrency** – Managing multiple tasks that execute within a program.
- These concepts extend Java's capabilities and help developers build more complex applications.
- They are particularly useful when developing applications that communicate with external systems and handle multiple operations.

## 03 — Video Downloading and Streaming

- Downloading and streaming are two different ways of accessing video content.
- **Downloading** involves transferring the complete video file to a device before or while preparing it for playback.
- **Streaming** allows users to play video while data is continuously received over a network.
- Streaming does not require the entire video to be downloaded before playback begins.
- Streaming quality depends not only on average internet speed but also on the consistency of data delivery.

### Variance and Streaming Quality

- Variance measures how much data packet arrival times differ from their average.
- A network connection may have a high average speed but still provide inconsistent packet delivery.
- **Low variance** means packets arrive at relatively consistent intervals, helping maintain a stable playback buffer.
- **High variance** means packet arrival times are unpredictable, which can cause the buffer to empty and result in video buffering.
- This is similar to the concept of jitter in computer networks.

## 04 — Statistical Measures and Variance

- Different statistical measures help describe and analyse data distributions.
- Important measures discussed include:

  - **Mean** – The average value of a dataset.
  - **Mode** – The value that occurs most frequently.
  - **Median** – The middle value when data is arranged in ascending or descending order.
  - **Variance** – Measures how spread out the values are from the mean.
  - **Standard Deviation** – Represents the square root of variance and indicates the typical spread of values.

- Variance is particularly important when analysing network performance because it helps identify inconsistencies in packet delivery.
- Population variance and sample variance use different formulas:

  - Population variance divides the sum of squared deviations by \(N\).
  - Sample variance divides the sum of squared deviations by \(n-1\).
- The sample variance uses \(n-1\) to account for the estimation of the population mean from a sample.

## 05 — SVG, XML and Vector Graphics

- SVG stands for **Scalable Vector Graphics**.
- SVG is an XML-based file format used to represent two-dimensional vector graphics.
- An SVG file stores graphical information as text rather than as a collection of individual pixels.
- SVG uses:
  - **Elements** to define shapes and graphical objects.
  - **Attributes** to specify properties such as position, dimensions, colour and appearance.
- Since SVG is written in plain text, it can be:
  - Transmitted easily over a network.
  - Edited using a text editor.
  - Version-controlled using Git.
  - Modified without losing the mathematical descriptions of its shapes.
- SVG represents the idea that vector graphics are mathematical descriptions of visual objects rather than fixed collections of pixels.

## 06 — Server-Side Rendering and Client-Side Rendering

- Rendering refers to the process of generating the visual content displayed to a user.
- Two important approaches discussed were Server-Side Rendering (SSR) and Client-Side Rendering (CSR).

### Server-Side Rendering (SSR)

- In SSR, the server performs the rendering work and sends the generated page to the client.
- It generally provides faster initial page loading.
- It can also improve Search Engine Optimisation (SEO).
- The server handles more of the rendering workload.

### Client-Side Rendering (CSR)

- In CSR, the browser performs most of the rendering work using JavaScript.
- The browser receives the necessary resources and builds the interface on the client side.
- It can provide faster subsequent interactions after the initial application has loaded.
- It reduces some of the rendering workload on the server.

- The main difference between SSR and CSR is **where the rendering work takes place**.
- The choice depends on application requirements, initial loading performance and subsequent user interactions.

## 07 — Image Storage and Object Storage

- Images can be stored using different storage approaches depending on the size and requirements of an application.
- A relational database can store image binary data or the file path pointing to an image.
- This approach can work well when dealing with a small collection of images.
- For large collections of high-resolution images, object storage is generally more suitable.

### Object Storage

- Object storage stores data as individual objects rather than traditional relational database records.
- Examples discussed include:
  - Amazon S3
  - Google Cloud Storage
- Object storage is useful for handling large collections of images and other media files.
- It provides advantages in scalability, redundancy and cost efficiency.
- For large-scale image storage, object storage is generally preferable to storing all image data directly inside a relational database.

## 08 — Abstract Window Toolkit (AWT)

- AWT stands for **Abstract Window Toolkit**.
- It is a Java framework used to create graphical user interfaces.
- AWT provides components such as buttons, text fields and windows.
- It is called abstract because Java provides a common programming interface that hides differences between operating systems.
- AWT delegates the creation and behaviour of many interface components to the operating system's native widgets.
- For example, a button created using AWT can appear like a native Windows button on Windows or a native macOS button on macOS.
- This allows Java developers to work with a consistent interface while the operating system handles platform-specific implementation details.

## 09 — Group Project Planning

- The lecture also included planning for our group project.
- Our project idea was a **List Matching Application**.
- The planned application involves displaying two lists in aligned columns.
- Users will be able to draw arrows between elements in the two lists to indicate matching relationships.
- The idea builds on the canvas drawing concepts introduced in Lecture 09.
- The planned implementation involves:
  - Canvas-based drawing.
  - Event listeners to detect user interactions.
  - Layout management to organise the two lists.
  - Drawing and displaying arrows between matching elements.
- This session focused on planning the project rather than implementing the complete application.

---

## Overall Reflection

This lecture helped me understand how Computer Graphics connects with Digital Image Processing and how different technical concepts contribute to building practical applications. I learned that streaming quality depends on the consistency of packet delivery rather than just average network speed, and how variance helps explain this behaviour.

I also gained a better understanding of SVG as an XML-based vector graphics format, the differences between Server-Side and Client-Side Rendering, and the advantages of object storage for managing large collections of images. The discussion about AWT helped me understand how Java provides a common interface while relying on operating-system-specific components.

Finally, planning the List Matching project helped me connect previously learned concepts such as canvas drawing, event listeners and layouts to a practical application. Overall, this lecture broadened my understanding of how graphics, networking, storage and software development concepts work together in real-world applications.
