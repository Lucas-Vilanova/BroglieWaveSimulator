# de Broglie Wave Simulator

An interactive Python simulation designed to visualize the wave nature of matter through the **de Broglie hypothesis**.

The project explores the relationship between wavelength, momentum and wave behavior through a dynamic graphical representation.

DISCLAIMER: THE CODE IS MOSTLY IN BRAZILIAN PORTUGUESE

## Installation

Extract the files and open the project folder in VSCode. Make sure both Python scripts are in the same folder.

Make sure you have Python in your computer and install 'customtkinter'. It's the library I used for the graphics.
Last but not least, run integrar.py.

## Features

- Interactive wave visualization.
- Dynamic wavelength scaling across orders of magnitude.
- Custom graphical interface built with Tkinter / CustomTkinter.
- Sine wave representation.
- Scientific notation for large and small scales.
- Neon-green wave visualization on a dark interface.

## Physics

The simulation is based on the de Broglie wavelength equation:


λ = h/p


Where:


- λ is the de Broglie wavelength.

  
- h is the Planck constant. (6.62607015 * 10^-34 J*s)


- p is the particle's momentum.


The equation describes the wave nature based on the particle it's related to.

The simulation also explores the relationship between the particle's velocity and the wave's phase velocity, using v phase = c² / v.


The phase velocity of a de Broglie wave can actually be faster than the speed of light, because of this last relation. But it doesn't break any laws of physics, since its phase velocity is not the speed that information or energy is being transported.

## Technologies

- **Python** — Main programming language.
- **Tkinter / CustomTkinter** — Graphical user interface.
- **Some old and good Mathematics (:** — Wave functions, logarithms and scientific notation.

## Project Goals

I actually made this for my school's science fair, so I could show people how to visualize such an important concept of quantum physics.

## Project Status

Experimental educational project, already completed.

Further improvements to the visualization, interface and mathematical representation are not planned, unless I need to use the project for something else.

## Screenshots

![DeBroglieImage](broglie-screenshot1.png)
