# SODA-Dataset
The SODA Dataset is a computer vision dataset containing aerial imagery of small objects captured at different altitudes.  The Small Objects from Different Altitude (SODA) Dataset contains 829 images and 6719 object annotations. The objects are annotated using polygons. 

![Test](/assets/images/soda_image_001.png)

## Download SODA Dataset
The SODA dataset is hosted on **Roboflow** for public access. The SODA Data repository on Roboflow can be accessed from [here](https://universe.roboflow.com/danielpisani/).
* Description: The 829 images are grouped into their respective altitude directory.
* Recommended usage: Test and validation using images captured from different altitudes.
* Preprocessing: No image pre-processing steps were applied to the images.
* Augmentation: No image augmentation steps were applied to the images.

Download Dataset Links:
| Altitude  | Link |
|----------|------|
| 01m | [SODA_01m_Dataset](https://app.roboflow.com/danielpisani/01m/8) |
| 05m | [SODA_05m_Dataset](https://app.roboflow.com/danielpisani/05m/22) |
| 10m | [SODA_10m_Dataset](https://app.roboflow.com/danielpisani/10m/15) |
| 15m | [SODA_15m_Dataset](https://app.roboflow.com/danielpisani/15m-wmp9b/29) |
| 20m | [SODA_20m_Dataset](https://app.roboflow.com/danielpisani/20m/15) |
| 25m | [SODA_25m_Dataset](https://app.roboflow.com/danielpisani/25m/10) |
| 30m | [SODA_30m_Dataset](https://app.roboflow.com/danielpisani/30m-l8lai/14) |


## Dataset Classes
* Clear Plastic Bottles (clear_plastic_bottle)
* Drink Cans (drink_can)
* Drink Cartons (drink_carton)
* Glass Bottles (glass_bottle)
* Glass Jars (glass_jar)
* Other Plastic Bottles (other_plastic_bottle)

## SODA Dataset Composition
* 1m (Captured using an iPhone SE): 452 images | 720 annotations
* 5m: 202 images | 1853 annotations
* 10m: 50 images | 1142 annotations
* 15m: 35 images | 958 annotations
* 20m: 30 images | 768 annotations
* 25m: 30 images | 716 annotations
* 30m: 30 images | 612 annotations

Altitudes are all AGL (Above Ground Level). Aerial images were captured using a combination of DJI Mini 2 and a DJI Air 2S drones. 

## SODA YOLOv8 Model

#### Image Preprocessing
- Auto-Orient
- Resize (640x40)
- Tile (5x5)
- Dropped 'unlabelled litter' class.

#### Image Augmentation
- No image augmentation steps applied for model training. 

## News
**January 27, 2024:** First upload of SODA dataset with 829 images and 6719 annotations. 
