## Recommended environment <br>推荐的环境

* **python version: `3.8`|`3.9`**

* **pip source: `https://pypi.org`(default)**

## Previous problems and solutions in [issues](https://github.com/svc-develop-team/so-vits-svc/issues) <br>在[issues](https://github.com/svc-develop-team/so-vits-svc/issues)中出现过的问题和解决方案

**Here are some problems that occurred in the previous issues. Due to the updating of dependency packages, these contents have certain timeliness. <br>这里是一些在issues中被提出过的问题，因为依赖的更新，这些内容具有一定的时效性**

<br>

### [`RuntimeError: output with shape[1,256] doesn't match the broadcast shape[200,256]`](https://github.com/svc-develop-team/so-vits-svc/issues/72#issue-1635667413)

This error is due to the `n_speaker` parameter in `config.json` does not match the actual number of speakers. <br>这个错误是由于`config.json`中的`n_speaker`参数与实际说话人的数量对不上导致的

* **[Solution: ](https://github.com/svc-develop-team/so-vits-svc/issues/72#issuecomment-1479493252)**

1. Set the `n_speaker` parameter in `config.json` to `1` , and so on if there is another number. <br>把`config.json`里的`n_speaker`改成`1`，如果是其他数字则以此类推

<br>

### [`ImportError: numpy.core.multiarray failed to import`](https://github.com/svc-develop-team/so-vits-svc/issues/57#issuecomment-1480790448)

```python
Process Process-1:
Traceback (most recent call last):
File "init.pxd", line 943, in numpy.import_array
RuntimeError: module compiled against API version 0x10 but this version of numpy is 0xf . Check the section C-API incompatibility at the Troubleshooting ImportError section at https://numpy.org/devdocs/user/troubleshooting-importerror.html#c-api-incompatibility for indications on how to solve this problem .

During handling of the above exception, another exception occurred:

Traceback (most recent call last):
File "/data/anaconda3/envs/sovits/lib/python3.8/multiprocessing/process.py", line 315, in _bootstrap
self.run()
File "/data/anaconda3/envs/sovits/lib/python3.8/multiprocessing/process.py", line 108, in run
self._target(*self._args, **self._kwargs)
File "/data/home/gxl/so-vits-svc/preprocess_hubert_f0.py", line 44, in process_batch
process_one(filename, hmodel)
File "/data/home/gxl/so-vits-svc/preprocess_hubert_f0.py", line 34, in process_one
f0 = utils.compute_f0_dio(wav, sampling_rate=sampling_rate, hop_length=hop_length)
File "/data/home/gxl/so-vits-svc/utils.py", line 156, in compute_f0_dio
import pyworld
File "/data/anaconda3/envs/sovits/lib/python3.8/site-packages/pyworld/init.py", line 7, in
from .pyworld import *
File "pyworld/pyworld.pyx", line 6, in init pyworld.pyworld
File "init.pxd", line 945, in numpy.import_array
ImportError: numpy.core.multiarray failed to import
```

* **[Solution: ](https://github.com/svc-develop-team/so-vits-svc/issues/57#issuecomment-1481100287)**

1. `pip install numpy==1.23.5`
2. `pip install -U scipy librosa numba`
3. `pip install numpy==1.23.5` if numpy is overwrote

<br>
