# c_cam - Simple Webcam Access in C for Windows

**c_cam** provides easy access to webcam functionality in pure C on Windows platforms. This project addresses the gap left by libraries like OpenCV, which no longer provide direct C APIs for webcam handling. Using `c_cam`, developers can initialize, capture, save images, and record video from a webcam, all from C code via a simple DLL and header interface.

## Features

- Initialize and release the webcam device
- Capture and save webcam frames (images) to disk
- Record short videos in AVI format
- Access frame data (size, pixel buffer, FPS etc.)
- Minimal, pure C API for easy integration in legacy or modern projects

## Project Structure

- **c_cam.dll** — Compiled dynamic library implementing the webcam functions  
- **c_cam_helper.h** — Header file declaring function prototypes for use in C programs  
- **record_video.c** — Example: records a 5-second video from the webcam  
- **c_cam_test.c** — Example: captures a photo, saves it, and optionally records a short video

## Getting Started

### 1. Prerequisites

- Windows PC
- C compiler (Visual Studio, MinGW, etc.)
- Webcam connected
- `c_cam.dll` and `c_cam_helper.h` placed in your project directory

### 2. Usage Example: Recording Video

Refer to `record_video.c` for a full example. Key steps:

```c
// record_video.c
#include <stdio.h>
#include <windows.h>

// Define function pointers for the DLL's C interface
typedef int (*c_cam_init_func)();
typedef int (*c_cam_capture_frame_func)();
typedef int (*c_cam_start_recording_func)(const char*, int, int, int);
typedef int (*c_cam_record_frame_func)();
typedef int (*c_cam_stop_recording_func)();
typedef int (*c_cam_release_func)();
typedef void (*c_cam_get_frame_size_func)(int*, int*);
typedef double (*c_cam_get_fps_func)();

int main() {
    printf("Attempting to load c_cam.dll...\n");

    HMODULE hDLL = LoadLibraryA("c_cam.dll");
    if (!hDLL) {
        printf("FATAL: Failed to load c_cam.dll\n");
        return 1;
    }
    printf("SUCCESS: c_cam.dll loaded.\n");

    // Get all the function pointers we need
    c_cam_init_func c_cam_init = (c_cam_init_func)GetProcAddress(hDLL, "c_cam_init");
    c_cam_capture_frame_func c_cam_capture_frame = (c_cam_capture_frame_func)GetProcAddress(hDLL, "c_cam_capture_frame");
    c_cam_start_recording_func c_cam_start_recording = (c_cam_start_recording_func)GetProcAddress(hDLL, "c_cam_start_recording");
    c_cam_record_frame_func c_cam_record_frame = (c_cam_record_frame_func)GetProcAddress(hDLL, "c_cam_record_frame");
    c_cam_stop_recording_func c_cam_stop_recording = (c_cam_stop_recording_func)GetProcAddress(hDLL, "c_cam_stop_recording");
    c_cam_release_func c_cam_release = (c_cam_release_func)GetProcAddress(hDLL, "c_cam_release");
    c_cam_get_frame_size_func c_cam_get_frame_size = (c_cam_get_frame_size_func)GetProcAddress(hDLL, "c_cam_get_frame_size");
    c_cam_get_fps_func c_cam_get_fps = (c_cam_get_fps_func)GetProcAddress(hDLL, "c_cam_get_fps");

    // Check if all essential functions were found
    if (!c_cam_init || !c_cam_capture_frame || !c_cam_start_recording || !c_cam_record_frame || !c_cam_stop_recording || !c_cam_release) {
        printf("FATAL: Failed to find one or more essential functions in DLL.\n");
        FreeLibrary(hDLL);
        return 1;
    }

    // --- Start using the camera ---

    // 1. Initialize the camera
    printf("Initializing camera...\n");
    if (c_cam_init() != 0) {
        printf("ERROR: Camera initialization failed.\n");
        FreeLibrary(hDLL);
        return 1;
    }
    printf("SUCCESS: Camera initialized.\n");

    // 2. Get camera properties (FPS and dimensions)
    int width, height;
    c_cam_get_frame_size(&width, &height);
    printf("Camera resolution: %dx%d\n", width, height);

    double fps_d = c_cam_get_fps ? c_cam_get_fps() : -1.0;
    int fps = (fps_d > 0) ? (int)fps_d : 30; // Use camera FPS or default to 30
    printf("Camera FPS: %d\n", fps);

    // 3. Start video recording
    const char* video_filename = "five_second_video.avi";
    printf("Starting video recording to '%s'...\n", video_filename);
    if (c_cam_start_recording(video_filename, fps, width, height) != 0) {
        printf("ERROR: Failed to start video recording.\n");
        c_cam_release();
        FreeLibrary(hDLL);
        return 1;
    }
    printf("SUCCESS: Recording started.\n");

    // 4. Loop for 5 seconds, capturing and recording frames
    int total_frames = 5 * fps;
    printf("Recording for 5 seconds (%d frames)...\n", total_frames);

    for (int i = 0; i < total_frames; i++) {
        if (c_cam_capture_frame() != 0) {
            printf("WARNING: Failed to capture frame %d. Continuing...\n", i + 1);
            continue;
        }

        if (c_cam_record_frame() != 0) {
            printf("ERROR: Failed to record frame %d. Aborting.\n", i + 1);
            break;
        }

        // Print progress every second
        if ((i + 1) % fps == 0) {
            printf("  Recorded %d/%d frames (%.1fs)...\n", i + 1, total_frames, (double)(i + 1) / fps);
        }
    }

    // 5. Stop recording
    printf("Stopping recording...\n");
    if (c_cam_stop_recording() != 0) {
        printf("WARNING: Failed to properly stop recording.\n");
    } else {
        printf("SUCCESS: Recording stopped.\n");
    }

    // 6. Release the camera
    printf("Releasing camera...\n");
    c_cam_release();

    // --- Cleanup ---
    FreeLibrary(hDLL);
    printf("\nDONE! Video should be saved as '%s'.\n", video_filename);

    return 0;
} 

```

### 3. Usage Example: Taking a Photo

Refer to `c_cam_test.c`:

```c
// c_cam_test.c snapshot test
#include <stdio.h>
#include <windows.h>

typedef int (*c_cam_init_func)();
typedef int (*c_cam_capture_frame_func)();
typedef int (*c_cam_save_frame_func)(const char*);
typedef int (*c_cam_start_recording_func)(const char*, int, int, int);
typedef int (*c_cam_record_frame_func)();
typedef int (*c_cam_stop_recording_func)();
typedef int (*c_cam_release_func)();
typedef void (*c_cam_get_frame_size_func)(int*, int*);
typedef unsigned char* (*c_cam_get_frame_data_func)();

int main() {
    HMODULE hDLL = LoadLibraryA("c_cam.dll");
    if (!hDLL) {
        printf("Failed to load c_cam.dll\n");
        return 1;
    }

    // Get function pointers
    c_cam_init_func c_cam_init = (c_cam_init_func)GetProcAddress(hDLL, "c_cam_init");
    c_cam_capture_frame_func c_cam_capture_frame = (c_cam_capture_frame_func)GetProcAddress(hDLL, "c_cam_capture_frame");
    c_cam_save_frame_func c_cam_save_frame = (c_cam_save_frame_func)GetProcAddress(hDLL, "c_cam_save_frame");
    c_cam_start_recording_func c_cam_start_recording = (c_cam_start_recording_func)GetProcAddress(hDLL, "c_cam_start_recording");
    c_cam_record_frame_func c_cam_record_frame = (c_cam_record_frame_func)GetProcAddress(hDLL, "c_cam_record_frame");
    c_cam_stop_recording_func c_cam_stop_recording = (c_cam_stop_recording_func)GetProcAddress(hDLL, "c_cam_stop_recording");
    c_cam_release_func c_cam_release = (c_cam_release_func)GetProcAddress(hDLL, "c_cam_release");
    c_cam_get_frame_size_func c_cam_get_frame_size = (c_cam_get_frame_size_func)GetProcAddress(hDLL, "c_cam_get_frame_size");
    c_cam_get_frame_data_func c_cam_get_frame_data = (c_cam_get_frame_data_func)GetProcAddress(hDLL, "c_cam_get_frame_data");

    if (!c_cam_init || !c_cam_capture_frame || !c_cam_save_frame || !c_cam_release) {
        printf("Failed to find essential functions in DLL\n");
        FreeLibrary(hDLL);
        return 1;
    }

    // Initialize camera
    printf("Initializing camera...\n");
    int result = c_cam_init();
    if (result != 0) {
        printf("Camera initialization failed with code: %d\n", result);
        FreeLibrary(hDLL);
        return 1;
    }

    // Capture a frame
    printf("Capturing frame...\n");
    result = c_cam_capture_frame();
    if (result != 0) {
        printf("Frame capture failed with code: %d\n", result);
        c_cam_release();
        FreeLibrary(hDLL);
        return 1;
    }

    // Get frame info
    int width, height;
    c_cam_get_frame_size(&width, &height);
    printf("Frame size: %dx%d\n", width, height);
    
    // Save the frame
    const char *filename = "capture.jpg";
    result = c_cam_save_frame(filename);
    if (result == 0) {
        printf("Frame saved as: %s\n", filename);
    } else {
        printf("Failed to save frame with code: %d\n", result);
    }

    // Example of video recording (if functions are available)
    if (c_cam_start_recording && c_cam_record_frame && c_cam_stop_recording) {
        printf("Starting video recording...\n");
        result = c_cam_start_recording("video.avi", 30, width, height);
        if (result == 0) {
            // Record 30 frames
            for (int i = 0; i < 30; i++) {
                c_cam_capture_frame();
                c_cam_record_frame();
                printf("Recorded frame %d\n", i+1);
            }
            
            c_cam_stop_recording();
            printf("Video recording saved as video.avi\n");
        } else {
            printf("Failed to start video recording with code: %d\n", result);
        }
    }

    // Release camera
    c_cam_release();
    FreeLibrary(hDLL);
    return 0;
} 
```

### 4. API Reference

**Essential Function Prototypes** (see `c_cam_helper.h`):

```c
int c_cam_init();
int c_cam_capture_frame();
int c_cam_save_frame(const char* filename);
int c_cam_start_recording(const char* filename, int fps, int width, int height);
int c_cam_record_frame();
int c_cam_stop_recording();
int c_cam_release();
void c_cam_get_frame_size(int *width, int *height);
double c_cam_get_fps();
unsigned char* c_cam_get_frame_data();
```

### 5. Notes & Limitations

- The first run may take extra time as the camera device is initialized.
- All interaction is done through function pointers loaded from `c_cam.dll`.
- Only Windows is supported (dependent on the Windows camera API).
- Designed for simple integration into any C project needing webcam access.
- Handles cleanup (camera release, DLL freeing) at exit.
- Output formats: `.jpg` for images, `.avi` for videos.

## Examples

- **Video**:  
  Run `record_video.c` to create a 5-second video ("five_second_video.avi").
- **Photo**:  
  Run `c_cam_test.c` for a single frame ("capture.jpg"). Optionally records a short video.

## License

MIT License (see LICENSE file if included)

## Acknowledgments

Created to address the gap in webcam access from C language on Windows, without relying on C++ libraries.
