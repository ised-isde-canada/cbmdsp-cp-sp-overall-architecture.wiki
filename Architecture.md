# Architecture
https://github.com/ised-isde-canada/cbmdsp-cp-sp-overall-architecture/issues/9

## 20210617 Architecture VSD diagram
[Architecture Diagram](https://github.com/ised-isde-canada/cbmdsp-cp-sp-overall-architecture/blob/master/documents/CB%20SP%20Arch_detailed_full_20210617.png)
![Architecture Diagram - 202210617](https://github.com/ised-isde-canada/cbmdsp-cp-sp-overall-architecture/blob/master/documents/CB%20SP%20Arch_detailed_full_20210617.png)

## High Level Architecture diagram subset
![High level architecture](https://github.com/ised-isde-canada/cbmdsp-cp-sp-overall-architecture/blob/master/documents/CB%20SP%20Arch_detailed_small_highlight_20210617.png)

## State Diagram
![State Diagram](https://github.com/ised-isde-canada/cbmdsp-cp-sp-overall-architecture/blob/master/documents/cb_sp_state_diagram.png)

## Throughput Notes

## AWS CLI - S3 sync

271,435,582,185 bytes (271.44 GB on disk) for 61 items

`aws s3 mb s3://upload-weather-lightning --region=us-east-1 `

`aws s3 sync /Volumes/8tb/radar/_radar_unprocessed_image_to_persist/tgz/ s3://upload-weather-lightning `

`upload: ./radar_atl.tgz to s3://upload-weather-lightning/radar_atl.tgz              `

`Completed 179.8 MiB/~28.2 GiB (3.6 MiB/s) with ~5 file(s) remaining (calculating...) `