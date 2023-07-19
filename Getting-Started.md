# Cartogram Maker Tutorial
## Installing the Application
### Requirements
- [Git](https://git-scm.com/)
- [Python](https://www.python.org/)
  - Python 3.11 or higher
  - Python [Tkinter](https://docs.python.org/3/library/tkinter.html) must also be installed
- [Poetry](https://python-poetry.org/)
### Instructions:
1. Clone the git repository
```
git clone https://github.com/kharanpv/Cartogram_Maker.git
```
2. Install all dependencies
```
poetry install
```
3. Run the application
```
poetry run main-app
```

## Opening the Application
When you first open the application, you will be greeted with the following screen (seen below). On this screen, you will see a button to create a new cartogram on the left. On the right, you will see a list of all previous cartogram projects that have been loaded into the application (these files are currently in JSON format at the time of writing but may be subject to change). You are given the option to [view](#view), [edit](#edit), and [download](#download) each project.

<img width="794" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/b2a59f27-b295-4e3e-b832-8ad1d3a60092">

## Creating your first cartogram
When clicking on the create button, you will be prompted with two options, browsing for a file on your computer, or to create with the built-in creation tool.

<img width="203" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/00863d02-2328-4b80-8e04-daab1f808abf">

Clicking the "Create with Creation Tool" button will bring up the built-in creation tool (seen below). To start creating your map in the creation tool, left-click anywhere on the canvas to put down a vertex for a polygon. When you click again at a different location, a new vertex will be placed at the mouse's location and a line will connect from the last vertex placed down to the current vertex placed down. To create a polygon, click near the location of any pre-existing vertex and it will enclose the polygon with those sets of vertices.

> A vertex can be thought of as the corner of a polygon/shape. This means that a polygon/shape is a set of vertices/corners.

<img width="796" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/8853ace4-4a91-4a36-82fa-3b072f1bd0ef">

Below is an example of the kinds of shapes that can be created.

<img width="796" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/02ad772d-9d62-44ef-80da-9a12f0b59a14">

### Zoom
The plus and minus buttons at the bottom right are the zoom-in and zoom-out buttons respectively. These allow you to zoom in and out as far as needed to get the best accuracy in making your map!

## Generating the cartogram
Once you have your map created, ensure that all polygons are enclosed and that every polygon has an associated value with them. Once that is complete, click the "Generate" button to generate your cartogram. A new window will pop up with your generated cartogram for you to view and download!

<img width="796" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/ce54e000-ee35-443e-bc06-98065de71fa7">

## Cartogram Projects
<img width="794" alt="image" src="https://github.com/kharanpv/Cartogram_Maker/assets/51800848/b2a59f27-b295-4e3e-b832-8ad1d3a60092">

<a name="view"></a>
### Viewing a loaded cartogram project
To view a previous cartogram project that you have created or downloaded, click on the "View" button to see the cartogram again.

<a name="edit"></a>
### Editing a pre-existing cartogram project
To edit a previous cartogram project that you have created or downloaded, click on the "Edit" button to see the map and its data. This will open up the built-in creation tool and pre-populate the canvas with your map.

<a name="download"></a>
### Downloading loaded cartogram project
To download a previous cartogram project that you have created or downloaded, click on the "Download" button to download the cartogram. It will download the original map and the generated cartogram in the specified file format to your computer's download folder.

> The two supported file formats currently are PNG and SVG file types.

## Error Messages
### Unfinished Map
This error means that either there is an open polygon in the map or a polygon does not have an associated value. Double-check that all polygons are closed and have data values associated with them.
![image](https://github.com/kharanpv/Cartogram_Maker/assets/51800848/3406286b-914d-4242-9249-ae5a93b89054)
### Invalid JSON structure
This error means that the JSON structure provided to the application is invalid. Double-check that the JSON format is complete and follows the specification given by the Cartogram Maker.
![image](https://github.com/kharanpv/Cartogram_Maker/assets/51800848/9a7e4e92-c3b1-4ae4-a551-aca0775e5906)
