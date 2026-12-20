# Road Damage Detection and Mapping Alerts

**Road Crack, Pothole, and Open Manhole Detection with Mapping and Alerting**

## Project Overview

Road infrastructure damage, including cracks, potholes, and open manholes, creates serious safety risks for pedestrians and drivers. This project develops an AI-based road damage detection and location-mapping system to identify these hazards and support automated reporting.

The system uses an enhanced **CBAM-YOLOv8** object detection architecture to identify different types of road damage. It also integrates OCR-based GPS coordinate extraction to associate detected hazards with geographic locations, enabling location mapping and automated alerts.

## Key Features

- **Multi-class Detection:** Identifies road cracks, potholes, and open manholes.
- **Attention Mechanism:** Integrates Convolutional Block Attention Module (CBAM) into YOLOv8 to improve feature representation.
- **GPS Coordinate Extraction:** Uses OCR to extract geographic coordinates from relevant visual information.
- **Location Mapping:** Connects detected road hazards with their geographic locations.
- **Automated Alerts:** Supports location-based reporting of detected infrastructure hazards.

## Methodology

The proposed system combines deep learning-based object detection with location extraction and mapping.

1. **Image Acquisition:** Collects road images containing different infrastructure defects.
2. **Preprocessing:** Prepares images for object detection.
3. **Object Detection:** Applies the CBAM-YOLOv8 architecture to detect and classify road damage.
4. **Coordinate Extraction:** Uses OCR to extract GPS coordinates.
5. **Location Mapping:** Associates detected objects with geographic coordinates.
6. **Automated Reporting:** Generates location-based information to support hazard reporting and alerts.

## Model Architecture

The project uses **CBAM-YOLOv8m**, integrating the Convolutional Block Attention Module (CBAM) into the YOLOv8 architecture.

CBAM combines channel attention and spatial attention to help the model focus on informative features and spatial regions during object detection.

## Performance

The proposed CBAM-YOLOv8m model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| mAP@50 | 82.2% |
| Recall | 76.4% |

Class-wise mAP@50:

| Class | mAP@50 |
|---|---:|
| Road Cracks | 72.2% |
| Potholes | 81.0% |
| Open Manholes | 93.3% |

## Technologies Used

- Python
- PyTorch
- YOLOv8
- CBAM (Convolutional Block Attention Module)
- Optical Character Recognition (OCR)
- Computer Vision
- GPS Coordinate Extraction
- Geographic Location Mapping

## Research Contribution

This project combines computer vision, attention-based object detection, OCR, and geographic information extraction into a unified road hazard detection and reporting framework.

The objective is to move beyond simply detecting road damage by connecting visual predictions with geographic locations, supporting practical infrastructure monitoring and automated hazard reporting.

## Publication

A first-author research paper based on this work was accepted at **ICTIS 2026**.

**Paper Title:** Potholes, Cracks, and Open Manholes Detection using CBAM-YOLOv8 and GPS Coordinate Extraction via OCR for Location Mapping and Automated Alerts.

## Author

**Sabid Rahman**

BSc in Computer Science and Engineering (Major in Artificial Intelligence)  
Bangladesh University of Business and Technology (BUBT), Bangladesh.

GitHub: [@sabid02](https://github.com/sabid02)

---

*This repository contains the implementation and research materials associated with the project.*
