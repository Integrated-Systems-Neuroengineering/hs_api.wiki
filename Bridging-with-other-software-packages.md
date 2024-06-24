# Convert PyTorch-based Model into HiAER-Spike Format

The HiAER-Spike software stack also supports the conversion of networks defined in other popular spiking neural network packages to be converted and run on the system.

Currently, networks created in the following packages can be converted and run on HiAER-Spike:
* SpikingJelly
* snnTorch

There are several steps to convert a PyTorch Model to the HiAER-Spike network definition, we will work through the process using an example linear model trained on MNIST with SpikingJelly. 

## Network Definition

```python
# imports
from spikingjelly.activation_based import neuron, functional, surrogate
import torch 
import torch.nn as nn


class net(nn.Module): 
    def __init__(self, features = 1000): 
        super().__init__() 
        self.flat = nn.Flatten()
        self.linear1 = nn.Linear(28 * 28, features, bias=False) 
        self.lif1 = neuron.LIFNode(surrogate_function=surrogate.ATan()) 
        self.linear2 = nn.Linear(features, 10, bias=False) 
        self.lif2 = neuron.LIFNode(surrogate_function=surrogate.ATan()) 
    def forward(self, x): 
        x = self.flat(x)
        x = self.linear1(x) 
        x = self.lif1(x) 
        x = self.linear2(x) 
        x = self.lif2(x) 
        return x
```


## BatchNorm Folding 
The first step of the conversion process is to fold the BatchNorm layers into previous CNN layers as the normalization process is not supported on HiAER-Spike. 

```python

from hs_api.converter.cri_converter import BN_Folder

# Set the model to evaluation mode 
net.eval()

bn = BN_Folder()
net_bn = bn.fold(net)

```

## Quantization 
Following the batch normalization folding, we need to quantize the weight of the model and threshold of the spiking neurons from floating point numbers to int16 data type that is supported by the FPGA. To quantize the model, we need to provide a parameter alpha that approximates the range of the weights. 4 is a number that we found works well with SNN models trained with SpikingJelly. This parameter can be adjusted with hyperparameter tuning to further minimize the accuracy lost after quantization. 

```python

from hs_api.converter.cri_converter import Quantize_Network

alpha = 4
qn = Quantize_Network(w_alpha=alpha)
net_quan = qn.quantize(net_bn)

```

## Unrolling the weight
To build the connection dictionary defined for a HiAER Spike network, we will unroll the weight of each of the PyTorch layer in the model. We currently support 3 different PyTorch layer: 
* nn.Linear()
* nn.Conv2D()
* nn.MaxPool2d()

The converter is designed to work with different model architectures and maximize flexibility. It can convert the entire model or specific subcomponents based on the input_layer and output_layer parameters. In this example, I will demonstrate how to use it to convert the entire model. 

```python
from hs_api.converter.cri_converter import CRI_Converter

input_layer = 1 #first pytorch layer that acts as synapses, indexing begins at 0 
output_layer = 4 #last pytorch layer that acts as synapses
snn_layers = 2 # number of snn layers 
input_shape = (1, 28, 28)
backend = 'spikingjelly'
v_threshold = qn.v_threshold
    
cn = CRI_Converter(num_steps = args.T,
                   input_layer = input_layer, 
                   output_layer = output_layer, 
                   input_shape = input_shape,
                   snn_layers = snn_layers,
                   backend = backend,
                   v_threshold = int(v_threshold))

cn.layer_converter(net_quan)
```

## Initiate the HiAER Spike SNN

Now we have converted the network into HiAER Spike compatible format, we can define the a HiAER Spike SNN using the converter object. 

```python

config = {}
config['neuron_type'] = "I&F"
config['global_neuron_params'] = {}
config['global_neuron_params']['v_thr'] = int(qn.v_threshold)

softwareNetwork = CRI_network(dict(cn.axon_dict),
                              connections=dict(cn.neuron_dict),
                              config=config,target='simpleSim', 
                              outputs = cn.output_neurons,
                              coreID=1)
```







