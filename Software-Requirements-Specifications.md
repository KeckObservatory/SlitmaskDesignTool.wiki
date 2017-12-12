# Introduction
## Purpose
This project's purpose is to create a slitmask design tool or tools to replace the aging dsimulator (DEIMOS) and autoslit (LRIS) facilities. Both dsimulator and autoslit have been developed by third parties and are increasingly difficult to install, use, and support. The core function of these tools is to use a list of targets defined in RA/DEC space and assign them to slits that can be milled by our summit milling machine. 
## Document Conventions
* RA/DEC: Right Ascention, Declination
* DAR: Differential atmospheric refraction
* Slitmask database: The current version of the database, hosted at [UCO/Lick](https://spg.ucolick.org/cgibin/Masks/login.cgi)
* FITS image: Flexible Image Transport System file. For our purposes, we will assume that images contain astrometric information
* PA: position angle

## Project Scope
The project is focused on reproducing the existing capabilities of Autoslit and Dsimulator. Additional features are discussed in the appropriate section. There is no discussion of a replacement for the slitmask database and no discussion of a replacement for MAGMA, the MOSFIRE slitmask design software; at the same time, the project should not close off the possibility of future MOSFIRE support with design choices made to support DEIMOS and LRIS.

# Overall Description
## Features
At its core, the slitmask design software provides a graphical user interface which provides a view on a portion of the sky and an overlay of a precise representation of the focal plane of the specific instrument. In the case of DEIMOS, this corresponds to four detectors, with gaps in between; for LRIS, both the red and blue sides have two detectors, with different size gaps in between. The view of the sky is provided either by a user provided image such as FITS image or a digital survey image such as DSS. The user provides a catalog of objects in a format specified below. The catalog is loaded and displayed on the GUI. Using one of the available methods described below, slits are then assigned to the catalogs objects or to a subset of them. In addition, both LRIS and DEIMOS use alignment stars to align the telescope with the field. In both cases, these are special slits with a standard size of 4" x 4". The overlay of the field of view should also contain the footprint of the guiders (one in the case of DEIMOS, two in the case of LRIS: offset and slit guider), so that the user can verify if a suitable guide star is present.
## Operating environments
If a stand-alone tool is envisioned, then the tool should run at least in the OsX and Linux environments. Solaris and Windows are not required. If we opt for a web tool, then the tool should run on the most commonly used browsers such as Firefox, Mozilla, Chrome, Internet Explorer, Safari. 
## Inputs
Input is provided in the form of an objects catalog. The format is to be defined, but it must contain the following.
For each target:
* position: mandatory, specified in the RA/DEC format
* type: mandatory, either science target or alignment star
* priority: mandatory, expressed numerically
* epoch of coordinates: mandatory
* slit dimensions: optional
* slit orientation: optional

There are a number of pieces of information that are required by the slitmask database, such as author and use date. There are also observing information that are used to calculate the correct position of the slits, such as hour angle and expected wavelength range for DAR correction. It is our choice if we want to add these entries to the input file or if we want to have them as entry fields in the GUI/Web tool.

## Outputs
* mask design information in any new format that we decide to adopt as a standard format
* a list of accepted/rejected objects with a record of the mask design: this is still TBD but the main purpose would be to able to reproduce the mask design at a later time

The chosen output format should be readily translatable to:

* a format suitable for integration in FITS headers for science data
* mask design information in the format required by the slitmask database (TBD)
* graphic output for the observers' records: it could be a jpeg capture of the screen, a pdf/ps output, or a ds9 region file. Essentially, something that can be used as a finding chart and to verify the objects selections

# Functional Requirements
## Required Functionalities
* display a sky image (user or dss)
* overlay the instrument focal plane layout with detectors and gaps
* the rendering of the detector plane back to the slit mask plane must be transformed according to the actual distortion of the instrument
* the rendering of the slit mask plane back to the sky must be transformed according to the actual distortion of the instrument
* display list of targets, possibly with a graphical way to represent the priorities (size of the marker, for example)
* move the center of the focal plane
* change the PA
* manually add a slit on a target
* automatically add slits using a parameter space (minimum/maximum slit length, minimum separation between adjacent slits) and an optimization algorithm (maximize priority, maximize number of targets...)
* modify a slit (change length, width, PA)
* erase a slit
* erase all slits and start over
* modify an object type (from alignment to science and viceversa)
* rejection (or warning) of masks that cannot be milled, are outside of the field of view, or are in the ccd gaps
## Desirable (Optional) Functionalities
* Automatically determine the mask center and PA to optimize the priorities or the number of targets
* Produce multiple masks for the same catalogs if a single mask cannot accommodate all the targets (this is an uncommon use but not impossible)
* Ability to add overlapping slits if the wavelength range is small enough that the spectra do not overlap
* Ability to display the wavelength range on the graphical display
* Add support for MOSFIRE

# Non-Functional Requirements
**Availability:** The software has to be available almost all the time. Observers might need to submit a mask at the last minute and at any time.

**Correctness:** The software must produce masks that are as accurate as the masks produced by dsimulator and autoslit as far as the overall milling code and focal plane positions are concerned.

**Backward compatibility:** The software must be able to work with the existing slitmask database.

**Maintainability:** The developers and, possibly, the Support Astronomers should be able to maintain the software and a precise maintenance responsibility should be identified within the software group.

**Usability:** Installation should be as easy as possible and the GUI should be as self-explanatory as possible. The catalog file should also be user-friendly (examples: both tabs and spaces should be allowed, different formats for RA/DEC should be possible...)