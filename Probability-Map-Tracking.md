## Introduction

The tracking node takes the noisy observation data *(position of targets)* from the object detector, and is maintaining a probability map of the entire surveillance area *(perimeter)* to estimate the targets' position more accurately. If there are multiple trackers watching on the same perimeter, all of them will also communicate with each other and make a consensus.

## Components

### Grid Map Class
The grid map class is designed to manage the probability map data. It can handle the coordinates converting, map updating and fusing, also responsible for outputting the estimated results.

### Tracker Class
Every tracking robot *(whether it is a drone or a ground robot)* runs this node. It's responsible for receiving data from the object detector, reformat the data so that it can fit into the grid map class.

When there are multiple tracking robots, the node will finish a map updating process by two steps. **First**, the data from the local detectors are transformed and sent to the consensus network. The detection data from other trackers is then received and integrated into the local probability map. **Second**, the updated probability map will be broadcasted to the consensus network again for achieving a final consensus. Each tracker will pull down neighbors' map and fuse them all with the local map.

Here is a [Demo Video](https://github.com/uscresl/resl-coverage/blob/dfa8c3ec612659ddf8b0695fdd2ce6207a75f419/Docs/Vids/2_targets_3_trackers_consensus_demo.m4v) shows that how the consensus step will let trackers get targets' information even the tracker itself can not see the target directly.

### Benchmark Node
The benchmark node is collecting estimation message from trackers and the ground truth from targets. Then it will compute and plot the Root Mean Square Error *(RMSE)* value to measure how good is the estimation from trackers.

It's also publishing the Marker message to Rviz to simply visualize the estimation data.

## Run and test

`integration_polypixel.yaml` can start USC scenario.

Pull the polypixel environment from [polypixel_ros](https://gitlab.sitcore.net/arl/robotics-simulation/polypixel_ros) and place it in `dcist-virtual-testbed/launch/environments`, then run `git lfs pull` within the `polypixel_ros` folder

The `dc` script is a helper script which handles all the Docker things. The USC scenario can be started up by the following:

```bash
./dc stop all && ./dc down
./dc generate integration_polypixel.yaml
# everytime after changed the code, a rebuild process is needed
./dc build
./dc up -d
./dc start simulator && ./dc start control_station
# in this scenario we have 4 trackers
./dc start tracker1 -f # -f means to show the log
./dc start tracker2
# start 2 moving targets
./dc start target1
./dc start target2
# this will attach a bash session to the tracker container
./dc exec tracker1_master bash 
```

After the simulator has been started, we can see the unity window of the polypixel city and a Rviz window showing the map of the city. Our robots is running in this simulator.
![unity_window_and_rviz](https://github.com/uscresl/resl-coverage/blob/dfa8c3ec612659ddf8b0695fdd2ce6207a75f419/Docs/Pics/unity_window_and_rviz.png)

The benchmark node will also plot the ground truth and estimated position.
![Groundtruth_vs_estimation](https://github.com/uscresl/resl-coverage/blob/dfa8c3ec612659ddf8b0695fdd2ce6207a75f419/Docs/Pics/estimation_vs_groundtruth.png)
