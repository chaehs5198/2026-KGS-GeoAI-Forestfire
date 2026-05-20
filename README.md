# 2026 대한지리학회 GeoAI 공모전 프로젝트.
- Sentinel-2 위성영상을 이용하여 산불 피해지를 탐지하고, 탐지 결과를 GeoTIFF, POLYGON 등의 공간정보로 제작하고 지도로 표출.
- 데이터 점검, 학습용 데이터 분할, 모델 학습 및 추론 과정 포함.

## Setup

1. Install Git.
2. Install Git LFS.
3. Clone the repository.

```bash
git clone https://github.com/chaehs5198/2026-KGS-GeoAI-Forestfire.git
cd 2026-KGS-GeoAI-Forestfire
git lfs install
git lfs pull
```

## Data

2016~2022년 대한민국에서 발생한 피해면적 1ha 이상의 산불 중 Sentinel-2 위성 영상으로 식별 가능한 것을 디지타이징한 자료
산불 303건, 영상-mask 353쌍 (개인 제작)
- [Reference repository](https://github.com/chaehs5198/sentinel2-forest-fire-segmentation-dataset-kr)

### Model weights
- 용량 문제로 모델 가중치는 Swin-Unet + imagenet 사전학습가중치 학습 버전만 업로드

### Main Workflow
1. '00_data_check.ipynb'
파일 구조, 크기, 데이터 분포 등 점검
2. '01_dataset_split.ipynb'
동일 산불의 서로 다른 영상은 동일한 데이터셋에 배정, 불균형 데이터셋의 '균형' 유지를 위한 데이터셋 분할
3. '02_train.ipynb'
Pytorch 기반, UNet & SwinUNet 학습
4. '03_inference.ipynb'
학습된 모델로 피해 지역 탐지, 공간정보 지도 표출 및 파일 작성

## Environment

본 프로젝트는 Python 3.13 환경에서 진행
전용 가상환경 생성 뒤 'requirements.txt' 이용하여 설치 권장

### conda
'''cmd
conda create -n name python=3.13
conda activate name
pip install -r requirements.txt
'''

### venv
'''cmd
python -m venv .venv
.venv\Scrips\activate
pip install -r requirements.txt
'''
venv 권장

## Dependancy

### Hardware
학습 및 추론, 데이터 전처리 등 진행: CPU: AMD 9700x RAM: 64GB GPU: RTX4060TI 16GB
### CUDA
CUDA Toolkit 버전: 12.4 

### Python Packages
torch>=2.0.0
torchvision>=0.15.0
segmentation-models-pytorch>=0.3.3
timm>=0.9.0
einops>=0.6.1
albumentations>=1.3.1
opencv-python-headless>=4.8.0
Pillow>=9.5.0
rasterio>=1.3.8
geopandas>=0.14.0
shapely>=2.0.0
xarray>=2023.10.0
netCDF4>=0.9.0
contextily>=1.4.0
numpy<2.0.0 
pandas>=2.0.0
matplotlib>=3.7.0
scikit-learn>=1.3.0
scipy>=1.11.0
jupyter>=1.0.0
ipykernel>=6.25.0

자세한 목록은 'requirementx.txt' 포함
