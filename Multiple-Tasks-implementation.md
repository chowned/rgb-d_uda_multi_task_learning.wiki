# Various implementations have been proposed in the multipleTasks folder and are described here.

The implementation used in the paper is run from **[run_best_hp.sh](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/run_best_hp.sh)**, using:
* [data_loader_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/data_loader_best_hp.py)
* [net_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/net_best_hp.py)
* [train_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/train_best_hp.py)
* [utils.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/utils.py)

There are a lot of parts that are unused, due to the number of tests that we run, but the most important things to notice are descibed below.
### [data_loader_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/data_loader_best_hp.py)
* line 38: we are giving information if flip is enabled ("do_flip") and what flip to do ("flip")
* line 114: DatasetGeneratorMultimodal receives as input the new flip transformation
* line 131-132: decides independently if we have to flip RGB and Depth
* line 177-180: after calculating the label for the pretext task, we update it with the label for other tasks accordingly with the Decimal Encoding that we chose

### [net_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/net_best_hp.py)
* line 95-131: the flippingClassifier network is not used, it was implemented as we wanted to play with different networks and to test other implementations. It is not used in any way and can be deleted.
* line 63: class_num=4 is the standard, but we give this parameter from our main ->train_best_hp.py
* line 10: when we tried to understand residual networks, we discovered that there is one called "bottleneck". So we decided to change and test other resnet, we discovered that resnet34 is a good compromise between accuracy and time used to train.

### [utils.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/utils.py)
* line 128: running tests on all source batches instead of standard

### [train_best_hp.py](https://github.com/chowned/rgb-d_uda_multi_task_learning/blob/main/multipleTasks/train_best_hp.py)
* line 16: debugging purposes for running locally
* line 19: calculating number of classes for the pretext task P
* line 95-111: when we needed to prepare datasets, we gave the new parameter "do_flip". Later we discovered that it could be omitted as it follows "do_rot"
* line 185: different classes for the pretext task according to line 19
* line 211-213: we tried different optimizers for 5 epochs, results were disgusting

