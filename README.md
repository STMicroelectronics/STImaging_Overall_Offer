## STImaging_Overall_Offer

![banner](images/STImaging_GitHub_banner.jpg)

### Overview

Welcome to the STMicroelectronics **Imaging Sensors Open-Source Hub**.

This repository is the central entry point to all ST imaging sensor software projects available on GitHub.

STMicroelectronics provides a comprehensive set of software solutions covering its entire [imaging sensors portfolio](https://www.st.com/en/imaging-and-photonics-solutions.html). Our imaging software projects are engineered to:

- **Simplify integration** into a wide range of embedded platforms through open-source drivers.
- **Shorten development cycles** and speed up time-to-market with turnkey imaging libraries, reference examples, and use cases.
- **Reduce development and maintenance costs** by offering reusable, well-documented building blocks.

This software offering is the ideal complement to our [imaging evaluation hardware kits and camera modules](https://www.st.com/en/evaluation-tools/imaging-evaluation-tools.html) that can be ordered online in just a few clicks.

### Repository Content

This repository contains only a README.md file that lists the repositories comprising the **ST Imaging software offering on GitHub**.

<table>
  <thead>
    <tr>
      <th rowspan="2">Product</th>
      <th colspan="2"><img src="images/icons/linux_icon.png" height="16em" alt="Linux"> Linux</th>
      <th colspan="2"><img src="images/icons/stm32_icon.svg" height="16em" alt="STM32"> MCU </th>
      <th rowspan="2">Description</th>
    </tr>
    <tr>
      <th>Drivers</th>
      <th>Applications</th>
      <th>Drivers</th>
      <th>Applications</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>vgxy61</td>
      <td><a href="https://github.com/STMicroelectronics/vgxy61-linux-driver">Driver</a></td>
      <td rowspan="5"><a href="https://github.com/STMicroelectronics/libcamera">Libcamera</a></td>
      <td rowspan="2"></td>
      <td rowspan="2"></td>
      <td>Automotive HDR Global Shutter 2.3Mp with 3.2um pixel and iBGA.</td>
    </tr>
    <tr>
      <td>vd55g0</td>
      <td><a href="https://github.com/STMicroelectronics/vd55g0-linux-driver">Driver</a></td>
      <td>Compact and high-sensitivity 0.38 megapixel monochrome global shutter image sensor.</td>
    </tr>
    <tr>
      <td>vd56g3</td>
      <td><a href="https://github.com/STMicroelectronics/vd56g3-linux-driver">Driver</a></td>
      <td><a href="https://github.com/STMicroelectronics/vd56g3-mcu-driver">Driver</a></td>
      <td rowspan="3"><a href="https://github.com/STMicroelectronics/brightsense-stm32n6dk-fmw">N6 Firmware</a><br/><a href="https://github.com/STMicroelectronics/mcu-img-sensor">img_sensor&nbsp;API</a></td>
      <td> Compact and high-sensitivity 1.53 megapixel global shutter image sensor.</td>
    </tr>
    <tr>
      <td>vd55g1</td>
      <td><a href="https://github.com/STMicroelectronics/vd55g1-linux-driver">Driver</a></td>
      <td><a href="https://github.com/STMicroelectronics/vd55g1-mcu-driver">Driver</a></td>
      <td>A tiny, smart, low power, 800 x 700, global shutter image sensor.</td>
    </tr>
    <tr>
      <td>vd1943</td>
      <td><a href="https://github.com/STMicroelectronics/vd1943-linux-driver">Driver</a></td>
      <td><a href="https://github.com/STMicroelectronics/vd1943-mcu-driver">Driver</a></td>
      <td>Feature-rich 5MP RGB-IR image sensor with dual global and rolling shutter.</td>
    </tr>
  </tbody>
</table>

### Get Started

1. Explore the linked repositories listed in this README.
2. Choose your:
    - Target platform (e.g. STM32, Raspberry Pi, other SoCs)
     - Target sensor(s) or module(s)
3. Follow the specific repositories’ instructions to:
    - Build and install drivers
    - Run demo applications
    - Integrate into your own project
For detailed product information, datasheets, and application notes, visit [st.com](https://www.st.com/) and search for your specific imaging solution.

### Communication and Support

We’re here to support you every step of the way through our community and support channels.

Join the [ST Imaging Community](https://community.st.com/t5/imaging-sensors/bd-p/imaging-sensors-forum) to:
- Get assistance anytime, anywhere.
- Discover useful tips and tricks from fellow community members.
- Share your projects and celebrate your accomplishments with us.

For more formal or project-specific support requests (for example: design support, product-related questions, or confidential topics), you can also contact us via the [ST Support Center](https://ols.st.com/).

We welcome your feedback whether you’re sharing a success, highlighting a challenge, or simply connecting.
Thank you for choosing **ST Imaging Solutions**; we look forward to seeing what you create.
