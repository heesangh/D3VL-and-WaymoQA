# [IEEE IV 2026] D3VL: Understanding Driving Scenes from 3D Time Series Data and Video with Language Models

This is the official repository for D3VL and Waymo Open Dataset QA extension published at IEEE IV 2026. Details are available at our [website](https://automotivesafety-lvlm.github.io)

WaymoQA extensions use Waymo Open Dataset **1.4.3**.

Waymo Open Dataset & WaymoQA extension download:
We use Waymo Open Dataset **1.4.3**. 

1. your google account must be registered with Waymo Open Dataset. https://waymo.com/open/ and follow Access Waymo Open Dataset.
2. https://console.cloud.google.com/storage/browser/waymo_open_dataset_v_1_4_3 then download individual files - training and testing
3. File structure should be:
     - WaymoQA:
     | - training
       | - segment-10017090168044687777_6380_000_6400_000_with_camera_labels.tfrecord
       .
       .
       
     | - testing
       | - segment-10084636266401282188_1120_000_1140_000_with_camera_labels.tfrecord
       .
       .
       
     | - train.jsonl
     | - test.jsonl
   
4. Environment setup
   > uv pip install waymo-open-dataset-tf-2-6-0==1.4.8 



TODO List:

- &#x2611; Release modified KITTI QA dataset on Huggingface 
- &#x2611; Release Waymo QA dataset extension (test) on GitHub
- &#x2611; Release Waymo QA dataset extension (train) on GitHub
- &#x2610; Release dataset utilities on GitHub
- &#x2610; Release demo code on GitHub
- &#x2611; Release additional results on our Webpage
- &#x2611; Release ArXiv paper
- &#x2611; IEEE Xplore proceedings
