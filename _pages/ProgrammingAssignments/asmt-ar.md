---
layout: assignment
permalink: /Assignments/Programming/AugmentedReality
title: "CS474: Human Computer Interaction - Augmented Reality"


info:
  coursenum: CS474
  points: 100
  goals:
    - To write a program that uses augmented reality to display dynamic educational material
    - To use opencv to create a dynamic image and display it as an AR overlay
  first_draft:
    description: "A short first draft, scored 1 to 3 in each category. Submit it by its due date and use the feedback in your final draft."
    rubric:
      - description: "Plan: problem and overlay sketch"
        one: "No plan yet."
        two: "A plan that names the problem but not what the overlay shows and where."
        three: "A chosen problem and a sketch of what the overlay will show, where, and how you will check it works."
      - description: "Working start: marker detection"
        one: "The detection example does not run on your machine."
        two: "The example runs, but only on a printed or displayed marker in perfect conditions."
        three: "The unmodified example detects your markers in live video, and you can show it."
      - description: "Questions for feedback"
        one: "No questions or notes."
        two: "A question is asked, but not what you tried."
        three: "Specific questions about what is hard, with what you already tried."
      - description: "Submitted on time"
        one: "Submitted after the draft deadline closed, or not submitted."
        two: "Submitted 1 or more days late, so the late penalty applies."
        three: "Submitted on or before the due date and time."
      - description: "Documentation and submission logistics"
        one: "No README or notes, or the draft is not where the directions say to put it."
        two: "Notes are included but do not say how to run what exists so far, or one link or file does not open."
        three: "A README or note says how to run what exists so far; the draft is submitted once, in the right place, and opens."
      - description: "Files, organization and naming"
        one: "Files are missing or unlabeled, or the folder holds build output, caches or secrets."
        two: "Files are present but some are extra, hard to find, or named so that no one can tell what they hold."
        three: "Only the needed files are included, with each part in its own folder or file, and with the names the assignment specifies or otherwise one convention of your choosing."
  rubric:
    - weight: 9
      description: "Marker detection and stable tracking"
      preemerging: "No marker or anchor region is detected, or the program does not run."
      beginning: "The marker is detected only when it is still, flat and well lit."
      progressing: "The marker (or anchor region) is detected and tracked through slow camera movement, with occasional dropouts."
      proficient: "The overlay stays on the marker (or anchor region) without jumping during moderate camera movement and lighting changes, and you handle dropouts, for example with cached corners."
    - weight: 10
      description: "Dynamic information image"
      preemerging: "The overlay is a stock or static image."
      beginning: "An image is generated in code but with fixed or made-up data."
      progressing: "An image is generated in code from the live or stubbed data, with layout problems."
      proficient: "A function draws the information image from changing data (Wi-Fi signal readings, or scavenger hunt clues and hot/cold cues), shown first in its own window, and you can read its text and shapes in the window."
    - weight: 9
      description: "Overlay warped onto the live video"
      preemerging: "Nothing is overlaid on the webcam view."
      beginning: "The image appears on the video but is not aligned with the marker."
      progressing: "The image is warped onto the marker with a homography, with visible edge artifacts or a jittery fit."
      proficient: "The generated image is warped onto the marker with a homography and a mask, aligned, with no visible artifacts, and updates as the data changes."
    - weight: 10
      description: "Chosen problem: content and data source"
      preemerging: "Neither problem (Wi-Fi hotspots or scavenger hunt) is attempted."
      beginning: "The problem is attempted, but the displayed information would not help a user."
      progressing: "The overlay shows useful information for the chosen problem, but the data source works only on one platform or is partly stubbed without saying so."
      proficient: "The overlay shows relative signal strengths at locations (or clues with hot/cold markers); the Wi-Fi or GPS data source works on your machine, or a stub is clearly labeled and explained."
    - weight: 7
      description: "Legibility and unobtrusiveness"
      preemerging: "The overlay cannot be read or hides the scene."
      beginning: "The overlay can be read only with coaching, or it covers most of the view."
      progressing: "A first-time user can read the overlay in most conditions, with one problem such as small text or low contrast."
      proficient: "A first-time user can read the overlay without coaching, and it does not hide the scene; tests while walking are described."
    - weight: 4
      description: "Testing in real conditions"
      preemerging: "The overlay was tested only on a desk, or not at all."
      beginning: "Testing in real conditions is mentioned without observations."
      progressing: "The overlay was tested with moving camera or changing light, with a few observations."
      proficient: "The report records what happened with a moving camera and changing light, where tracking or legibility broke down, and what you changed."
    - weight: 4
      description: "Design report: initial design and rationale"
      preemerging: "No design report is included."
      beginning: "A design report exists but describes the program only, with no reasons for the design choices."
      progressing: "The report describes the initial design and gives a reason for most choices, but is not in academic journal format or is missing the flowchart or figures."
      proficient: "A LaTeX report in academic journal format describes the initial design and the rationale for each major choice, with the flowchart or figures the assignment calls for."
    - weight: 4
      description: "Design report: stakeholder evaluation"
      preemerging: "No stakeholder testing is reported."
      beginning: "One tester is mentioned, but what they did and said is not recorded."
      progressing: "At least one outside tester's session is documented, including what they did, where they struggled and what they said."
      proficient: "Sessions with two or more stakeholders are documented, including what each did, where they struggled, what they said afterward, and what you concluded."
    - weight: 3
      description: "Design report: revisions from feedback"
      preemerging: "No revisions are described."
      beginning: "A change is mentioned but is not tied to any tester feedback."
      progressing: "At least one revision is described and tied to a specific observation or comment from a tester."
      proficient: "Each revision is tied to a specific observation or comment, with before and after descriptions and what you would still change."
    - weight: 6
      description: "Code quality and style guide"
      preemerging: "Code structure is absent or departs widely from the style guide, with no functions or one long block."
      beginning: "Code is split into a few functions, but it departs from the style guide in places or repeats code."
      progressing: "Code is split into functions whose names say what they do, and it mostly follows the style guide, with a few lapses."
      proficient: "Code is organized into small functions with one job each, no repeated code, and follows the style guide throughout."
    - weight: 4
      description: "Submitted on time"
      preemerging: "Submitted 5 or more days late, or not accepted because the deadline closed 10 days after the due date."
      beginning: "Submitted 2 to 4 days late, so the 10% per day late penalty applies for each day."
      progressing: "Submitted 1 day late, so one 10% late penalty applies."
      proficient: "Submitted on or before the due date and time."
    - weight: 3
      description: "Submission logistics"
      preemerging: "Nothing was submitted in the place the directions give, or the link or upload does not open."
      beginning: "Submitted in the right place, but a problem forced extra work: a broken link, a second copy, the wrong file type, or the wrong folder."
      progressing: "Submitted once in the right place and format, with one small slip, such as one link that asks for a login or one file in the wrong format."
      proficient: "Submitted once, in the place and format the directions give (the course repository or Canvas upload), with the code, README and report PDF together. Every link opens without a login request, and the work names its author (or every team member)."
    - weight: 5
      description: "Documentation"
      preemerging: "No README and few or no comments in the code."
      beginning: "A README or write-up exists but leaves out how to install and run the work, or the comments only restate the code."
      progressing: "The documentation covers the problem you chose, how to install the dependencies, the exact command to run the program, and answers to every question the assignment asks with one gap, and comments or explanations explain most non-obvious points."
      proficient: "The documentation covers the problem you chose, how to install the dependencies, the exact command to run the program, and answers to every question the assignment asks; comments and explanations say why, not just what; a grader can run or follow the work from the documentation alone."
    - weight: 3
      description: "All required files included"
      preemerging: "Two or more required items are missing, or they cannot be opened."
      beginning: "One required item is missing, or an item opens but is empty or unfinished."
      progressing: "Every required item is present, but one is hard to find or needs extra steps to open."
      proficient: "Every required item is present and opens: the program source, the README, the LaTeX design report as a PDF with its source, and any data or model files the program needs."
    - weight: 3
      description: "Nothing extraneous"
      preemerging: "The submission includes build output, caches or virtual environments, large downloaded data, API keys or other credentials, or several old copies."
      beginning: "Three or more unneeded items: compiled files, cache folders, IDE or operating system files, or duplicate and old versions."
      progressing: "One or two stray items, such as a .DS_Store file, a __pycache__ folder, or a leftover test file."
      proficient: "Only the required items are included: no compiled files, caches, IDE or operating system files, virtual environments, large data, old copies, or secrets such as API keys."
    - weight: 3
      description: "Organization"
      preemerging: "All files are in one folder, and the grader cannot tell which file is which part of the work."
      beginning: "Folders exist, but source code, data, report and README are mixed together, or formatting differs from file to file."
      progressing: "Each part has its own place, with one or two slips in folder structure or formatting."
      proficient: "source code, data, report and README each have their own folder or file, the README says where each one is, and formatting is the same throughout."
    - weight: 3
      description: "Naming"
      preemerging: "Names do not say what they hold, and the names the assignment specifies are ignored."
      beginning: "Some names follow the assignment, but many others do not say what they hold, or a reader cannot see any convention."
      progressing: "You use the names the assignment specifies; other names follow one convention of your choosing, with a few lapses."
      proficient: "You use the names the assignment specifies exactly; every other name follows one convention of your choosing, applied the same way throughout, and says what the item is."
    - weight: 10
      description: "Use of first-draft feedback"
      preemerging: "No sign that the first-draft feedback was read, and the revision does not mention it."
      beginning: "The feedback is mentioned, but the revision changes little."
      progressing: "The revision changes things in response to the feedback, and a short note says what changed and why."
      proficient: "The revision responds to the feedback throughout, and a short reflection says what changed, what did not, and why."
  readings:
    - rtitle: "Modalities - Augmented Reality Activity"
      rlink: "../../Activities/AugmentedReality"
    - rlink: "https://www.pyimagesearch.com/2021/01/04/opencv-augmented-reality-ar/"
      rtitle: "Rosebrock, A. - OpenCV Augmented Reality (AR)"
    - rtitle: "Creating your own image using numpy and opencv"
      rlink: "https://theailearner.com/2018/10/22/create-own-image-using-numpy-and-opencv/"
    - rtitle: "Drawing Functions in OpenCV"
      rlink: "https://docs.opencv.org/4.x/dc/da5/tutorial_py_drawing_functions.html"
    - rtitle: "Tracking ArUCo Markers"
      rlink: "https://aliyasineser.medium.com/aruco-marker-tracking-with-opencv-8cb844c26628"
tags:
  - modalities
  - eyetracking
  
---
## Purpose, Task, and Criteria

**Purpose.**  This assignment explores the design constraint that defines augmented reality: information must be presented *in* the user's view of the world without obstructing it.  You will practice composing computer vision building blocks (marker detection, homography, image overlay), generating dynamic visual content from live data, and evaluating legibility and unobtrusiveness with real users.

**Task.**  Choose one of the two problems below and implement it in Python with OpenCV: detect a marker (or use a fixed anchor region), generate a dynamic informational image, and warp it into the live webcam view.  Accompany the program with a LaTeX design report documenting your design rationale and stakeholder testing.

**Criteria.**  Your work is assessed with the rubric above.  Concretely, a strong submission overlays information that a first-time user can actually read and use, keeps tracking the marker through moderate camera motion, and documents how stakeholder feedback shaped the overlay's content and placement.  The milestones at the end of this page describe what should be working at each checkpoint.


In this assignment, you will incorporate [the augmented reality](../../Activities/AugmentedReality) program we explored in class into a user application.  Specifically, you will write a program to solve one of two problems:

- Wireless hotspot locations and relative signal strengths
- A scavanger hunt / capture the flag game on campus using clues and hot/cold markers to inform the user

For your application, detect a particular marker on the screen (if you like, you can use a marker other than the default ArUCo dictionary, or overlay your information over the entire screen without a marker), and create a dynamic image to display meaningful information on the webcam overlay.

In addition to your implementation, be sure to include a LaTeX design report in academic journal format (you can use [Overleaf](https://www.overleaf.com/) for this purpose) that describes your initial design, rationale, stakeholder evaluation, and any subsequent revisions you made from your stakeholder input.

## Example Code for ArUCo Card Detection and Image Overlay

Here is an example for how to detect the ArUCo Pantone Color Cards:

```python
# https://www.pyimagesearch.com/2021/01/04/opencv-augmented-reality-ar/
# pip install opencv-contrib-python imutils

import numpy as np
import argparse
import imutils
import sys
import cv2

# construct the argument parser and parse the arguments
ap = argparse.ArgumentParser()
ap.add_argument("-s", "--source", required=True,
    help="path to input source image that will be put on input")
args = vars(ap.parse_args())

cap = cv2.VideoCapture(0)
ret, image = cap.read()

source = cv2.imread(args["source"])

# Initialize a dictionary to store the last known corners for each ArUco marker
cached_corners = {}

while True:
    ret, image = cap.read()
    
    (imgH, imgW) = image.shape[:2]  
    
    print("[INFO] detecting markers...")
    arucoDict = cv2.aruco.getPredefinedDictionary(cv2.aruco.DICT_ARUCO_ORIGINAL)
    arucoParams = cv2.aruco.DetectorParameters()
    corners, ids, rejected = cv2.aruco.detectMarkers(image, arucoDict, parameters=arucoParams)

    cv2.aruco.drawDetectedMarkers(image, corners)
    
    # Update cached corners if new ones are found
    if ids is not None:
        for id_val, corner in zip(ids.flatten(), corners):
            cached_corners[id_val] = corner  # Update or add the corner for this ID
    
    # Check if we have all four required corners in the cache
    all_corners_found = all(id_val in cached_corners for id_val in [923, 1001, 241, 1007])
    
    if all_corners_found:
        # If all corners are found, update 'corners' to use the cached corners in order
        corners = [cached_corners[id_val] for id_val in [923, 1001, 241, 1007]]
        ids = np.array([923, 1001, 241, 1007]).reshape(-1, 1)  # Reshape for compatibility with later code
    else:
        print("[INFO] could not find 4 corners; found {}... press any key to continue or q to quit".format(len(cached_corners)))
        cv2.imshow("Input", image)
        key = cv2.waitKey(1) & 0xFF
        if key == ord('q'):
            break
        continue
    
    # Construct augmented reality visualization only if all corners are found
    print("[INFO] constructing augmented reality visualization...")
    refPts = [np.squeeze(corner) for corner in corners]  # Flatten corner arrays
    
    # Define the *destination* transform matrix, ensuring points are in the correct order
    (refPtTL, refPtTR, refPtBR, refPtBL) = refPts
    dstMat = [refPtTL[0], refPtTR[1], refPtBR[2], refPtBL[3]]
    dstMat = np.array(dstMat)
    
    # grab the spatial dimensions of the source image and define the
    # transform matrix for the *source* image in top-left, top-right,
    # bottom-right, and bottom-left order
    (srcH, srcW) = source.shape[:2]
    srcMat = np.array([[0, 0], [srcW, 0], [srcW, srcH], [0, srcH]])
    # compute the homography matrix and then warp the source image to the
    # destination based on the homography
    (H, _) = cv2.findHomography(srcMat, dstMat)
    warped = cv2.warpPerspective(source, H, (imgW, imgH))

    # construct a mask for the source image now that the perspective warp
    # has taken place (we'll need this mask to copy the source image into
    # the destination)
    mask = np.zeros((imgH, imgW), dtype="uint8")
    cv2.fillConvexPoly(mask, dstMat.astype("int32"), (255, 255, 255),
        cv2.LINE_AA)
    # this step is optional, but to give the source image a black border
    # surrounding it when applied to the source image, you can apply a
    # dilation operation
    rect = cv2.getStructuringElement(cv2.MORPH_RECT, (3, 3))
    mask = cv2.dilate(mask, rect, iterations=2)
    # create a three channel version of the mask by stacking it depth-wise,
    # such that we can copy the warped source image into the input image
    maskScaled = mask.copy() / 255.0
    maskScaled = np.dstack([maskScaled] * 3)
    # copy the warped source image into the input image by (1) multiplying
    # the warped image and masked together, (2) multiplying the original
    # input image with the mask (giving more weight to the input where
    # there *ARE NOT* masked pixels), and (3) adding the resulting
    # multiplications together
    warpedMultiplied = cv2.multiply(warped.astype("float"), maskScaled)
    imageMultiplied = cv2.multiply(image.astype(float), 1.0 - maskScaled)
    output = cv2.add(warpedMultiplied, imageMultiplied)
    output = output.astype("uint8")    
    
    # show the source image, output of our augmented reality
    cv2.imshow("Input", image)
    cv2.imshow("Source", source)
    cv2.imshow("OpenCV AR Output", output)
    print("press any key to continue or q to quit")
    key = cv2.waitKey(1) & 0xFF
    if key == ord('q'):
        sys.exit(0)
    else:
        continue
```

### Replacing the Stock Image with a Custom OpenCV Canvas

You can create your own objects and display them instead of a static image, if you like.  OpenCV creates a `canvas` object to represent these graphic panes, including images loaded from files.  So, you could remove the `source = cv2.imread(args["source"])` line (and the `argparse` code above it, which parses your command line arguments to obtain the file path of this source image), and replace it with something like `source = create_canvas()`, which is a function you can create.  Here's a demo function:

```python
def create_canvas(width=640, height=480):
    # Create an empty canvas
    canvas = np.zeros((height, width, 3), dtype=np.uint8)
    
    # Draw text on the canvas
    text = "Canvas for AR"
    text_color = (255, 255, 255)  # White color
    font = cv2.FONT_HERSHEY_SIMPLEX
    font_scale = 1
    thickness = 2
    text_size = cv2.getTextSize(text, font, font_scale, thickness)[0]
    text_x = int((width - text_size[0]) / 2)
    text_y = int((height + text_size[1]) / 2)
    cv2.putText(canvas, text, (text_x, text_y), font, font_scale, text_color, thickness)
    
    # Draw a shape on the canvas (in this case, a rectangle)
    shape_color = (0, 255, 0)  # Green color
    shape_start_point = (50, 50)
    shape_end_point = (width - 50, height - 50)
    cv2.rectangle(canvas, shape_start_point, shape_end_point, shape_color, thickness)
    
    return canvas
```

## Example Code for Measuring WiFi Signal Strength

Below is starter code to return a dictionary of WiFi names (SSID's) and their signal strengths:

```python
import subprocess
import re
import platform

def get_wifi_info(os_name):
    wifi_info = {}

    # Function to parse Linux Wi-Fi information
    def parse_linux(output):
        networks = {}
        current_ssid = None
        for line in output.split('\n'):
            ssid_match = re.search(r'SSID: (.+)$', line)
            signal_match = re.search(r'signal: (-\d+) dBm', line)
            if ssid_match:
                current_ssid = ssid_match.group(1)
                networks[current_ssid] = None  # Initialize the SSID with no signal strength
            elif signal_match and current_ssid:
                networks[current_ssid] = int(signal_match.group(1))
        return networks

    # Function to parse Mac Wi-Fi information
    def parse_mac(output):
        networks = {}
        for line in output.split('\n')[1:]:  # Skip the header line
            parts = line.strip().split()  # Remove leading spaces and split by whitespace
            if len(parts) >= 5:  # Ensure there are enough parts to include SSID, BSSID, etc.
                # The SSID could contain spaces, so we need to handle it specially
                # Since SSID can contain spaces and we assume it's at the beginning, we'll join all parts but the last five
                bssid = ' '.join(parts[:-5])  # Joining all parts except the last five assuming those are other metrics
                rssi = parts[-5]  # RSSI should now be the fifth last element, assuming fixed format
              
                # Validate and convert RSSI to integer
                try:
                    rssi_int = int(rssi)  # Convert RSSI to integer
                    # Check if BSSID is already in the dictionary, update if existing RSSI is weaker
                    if bssid not in networks or networks[bssid] < rssi_int:
                        networks[bssid] = rssi_int
                except ValueError:
                    # This can happen if RSSI is not a number, so we skip this line
                    continue
        return networks

    # Function to parse Windows Wi-Fi information
    def parse_windows(output):
        networks = {}
        # Windows netsh command has a different output format
        for block in output.split('\n\n'):
            ssid_match = re.search(r'SSID\s+\d+\s+:\s(.+)', block)
            signal_match = re.search(r'Signal\s+:\s(\d+)%', block)
            if ssid_match and signal_match:
                rssi = int(signal_match.group(1))  # Assuming % as signal 'strength'
                rssi = (rssi / 2) - 100 # convert from percentage to dB from -100 to -50
                networks[ssid_match.group(1)] = rssi
        return networks

    if os_name.lower() == 'linux':
        result = subprocess.run(['nmcli', '-t', 'device', 'wifi', 'list'], capture_output=True, text=True)
        wifi_info = parse_linux(result.stdout)
    elif os_name.lower() == 'mac' or os_name.lower() == 'darwin' or os_name.lower() == 'macos':
        result = subprocess.run(['/System/Library/PrivateFrameworks/Apple80211.framework/Versions/Current/Resources/airport', '-s'], capture_output=True, text=True)
        wifi_info = parse_mac(result.stdout)
    elif os_name.lower() == 'windows':
        result = subprocess.run(['netsh', 'wlan', 'show', 'networks', 'mode=Bssid'], capture_output=True, text=True, shell=True)
        wifi_info = parse_windows(result.stdout)
    else:
        raise ValueError("Unsupported operating system")

    return wifi_info

# Example usage:
os_name = platform.system()  # Automatically detect the OS
wifi_info = get_wifi_info(os_name)
print(wifi_info)
```

## Example Code for Determining the GPS Coordinates Corresponding to Your Location

Below is a function that returns your approximate latitude and longitude if geocoding services are available on your device:

```python
# pip install geocoder
import geocoder

def get_current_location():
    # Attempt to get the user's location using their IP address
    location = geocoder.ip('me')
    
    if location.ok:
        # Return a dictionary containing the latitude and longitude
        return {
            'latitude': location.lat,
            'longitude': location.lng
        }
    else:
        # Return a message indicating that the location could not be determined
        return "Location information is not available."

# Example usage:
print(get_current_location())
```

## Getting Started

Build this in three independently-testable layers:

1. **Run the marker detection example unmodified.**  Print your ArUCo cards (or display them on your phone), run the detection loop, and confirm the marker outlines render on the live video.  Camera, lighting, and library-version issues live here - flush them out first.
2. **Generate your information image by itself.**  Before any AR, write the function that draws your dynamic content (WiFi signal readings, or scavenger-hunt clues and hot/cold cues) into a plain numpy/OpenCV image, and show it in its own window.  Iterate on its layout and legibility separately - text that is hard to read in a flat window will be impossible once warped onto a marker.
3. **Wire up your data source.**  Test the WiFi signal-strength or GPS example code from this page on your machine in isolation (these are platform-dependent); fake the data with a stub if you need to keep moving.
4. **Combine: warp your image onto the marker.**  Replace the example's static source image with your dynamically generated one.  Start with the marker flat on a desk before walking around campus.
5. **Then walk.**  Test in real conditions - moving camera, changing light - and watch where tracking or legibility breaks down.  Those observations belong in your design report.

## Milestones

- **Checkpoint 1 (end of the first few days): detection works.**  The unmodified example detects your markers in live video on your machine.  You have chosen your problem and sketched what the overlay will show and where.
- **Checkpoint 2 (roughly halfway): the pieces work separately.**  Your dynamic information image renders correctly in its own window from real (or realistically stubbed) data, and the overlay pipeline warps a static image onto the marker stably.
- **Checkpoint 3 (several days before the deadline): the system works end-to-end.**  Your live data appears overlaid in the webcam view and updates as conditions change; a first-time user has tried it and could interpret the display; the design report is drafted.  Save the final days for tuning legibility and writing, not integration.

## What to Turn In

- Naming: name files clearly and use the same convention throughout.
- Your program's source code (`.py` files), with comments that explain why, not just what.
- Any small file your program needs, such as the marker image you printed or a stub data file. Do not include large data.
- `README.md`: the problem you chose (WiFi signal strength or scavenger hunt), how to install the dependencies, the exact command to run the program, and where the data comes from.
- Your design report as a PDF and its LaTeX source (`.tex` and any figures): your initial design, rationale, stakeholder evaluation, and revisions.
- Do not include: compiled files or `__pycache__` folders, virtual environments, IDE or operating system files (such as `.idea`, `.vscode` or `.DS_Store`), large downloaded data, old copies of your work, or API keys and other secrets. For a repository submission, add a `.gitignore` file that excludes these.
- Where to submit: submit through Canvas, as a link to your GitHub repository (make sure the link opens without a login request) or as one zip file. Submit once, and put your name at the top of the README and the report. This is an individual assignment unless your instructor tells you otherwise.
