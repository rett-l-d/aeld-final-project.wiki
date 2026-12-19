

# Overview

- I wrote a Char I2C driver to read data from an ADC ADS1115. The ADS board was source from Adafruit.

- After the image is deployed to the board I will instal an industrial runtime to run tasks in a deterministic fashion. The runtime application will open the chardriver and read the ADC value.

- The runtime will host a Webpage to display the reading value.

- My motivation is simply to learn more about the Linux eco-system at the hardware level, interfacing with peripherals to acquire real world signals.


![Block Diagram](block_diagram.png)

# Target Build System
- Plan to use Buildroot because of familiarity

# Hardware Platform
- I plan to use a an OrangePi board and its I2C interface. An ADS1115 ADC will be used to convert the Analog to Digital signal.



# Open Source Projects Used
- [Buildroot] (https://buildroot.org/) to build the OrangePi image.

# Previously Discussed Content
Plan to use aesdchar partially as a starting point implementing an additional layer for the I2C interface.

# New Content
- I2C access
- Implementation of a determinitic industrial application running on a runtime developed by Codesys for industrial/RT systems [Codesys](https://www.codesys.com)



# Shared Material
NA

# Source Code Organization

- Buildroot [Repo](https://github.com/rett-l-d/aeld-final-project)

- Application code will be hosted at [Repo](https://github.com/rett-l-d/aeld-final-project)


# Group Overview


## Team project members:

Lucas Rettore: Owner

# Schedule Page
[Schedule](https://github.com/users/rett-l-d/projects/3)