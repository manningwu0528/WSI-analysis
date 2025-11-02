# READ ME

## Pipeline
![Pipeline](Flow_Chart.jpg)

## Structure
```
README.md # user document

wsi-images11/
├── fixed_img_resized # preprocessed and low resolution fixed image
├── fixed_img # preprocessed and original resolution fixed image
├── fixed_img_patches # preprocessed and original resolution fixed image patches (256x256)
├── moving_img_resized # preprocessed and low resolution moving image
├── moving_img # preprocessed and original resolution moving image
├── moving_img_patches # preprocessed and original resolution moving image patches (256x256)
├── warped patches # warped image patches (e.g., 10_x0_y0.npy represents (0, 256)x(0, 256) for 10th warped image )
└── ... # intermediate warped images

CorrMLP/
├── training set # original data (full resolution and without preprocessing)
├── affine_para_all.csv # for manual alignment in registration stage
├── convert_data_to_npy.py # preprocess the data, convert it into .npy and then upload to s3 ('wsi-images11/fixed_img_resized', 'wsi-images11/moving_img_resized')
├── train_v3.py # train data and save the optimal model ('/home/ubuntu/models_0704/40.pt') in registration stage (also can directly submit run_train.sh)
└── extract_v4.ipynb # extract deformation fields for each data by optimal model and then warp images in patches and upload to S3 

AmyIVirtualStain-main/
├── all_fixed_slices # training data
├── all_warped_slices # groundtruth
├── model.ckpt # pretrained model
├── test_reg_attngan_dpm.py # test our data
└── all_predicted_slices # save for generated data
```