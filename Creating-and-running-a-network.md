# Defining A Network
The example network we'll define consists of 4 neurons (A, B, C, and D), 2 Axons, (&alpha; and &beta;), and 6 synapses.
![example_network](https://github.com/Integrated-Systems-Neuroengineering/hs_api/assets/87155106/c74939fb-3117-49be-9eb5-f07ced8e23e5)
## Import the Needed Libraries
```python
from l2s.api import CRI_network
```
## Defining the Configuration Dictionary
- specifies properties shared by every neuron in network
- *neuron_type* specifies the type of neuron model to use
- *global_neuron_params* is a sub-dictionary of the configuration dictionary
  - *v_thr* is in the *global_neuron_params* dictionary, it sets the membrane potential threshold for all neurons in the network
```python
configuration = {}
    configuration['neuron_type'] = "I&F"
    configuration['global_neuron_params'] = {}
    configuration['global_neuron_params']['v_thr'] = 4
```
## Defining a neuron model
- HiAER-Spike supports specifying different models for different neurons
- A set of model classes are provided
  - Currently only variants of the integrate and fire model provided by the LIF_neuron class are supported
- LIF_neuron models have 3 parameters
  - threshold: determines the membrane potential at which the neuron spikes and the potential is reset to zero
  - shift: controls the magnitude of random noise added to the membrane potential at each step. 0 
  - leak: controls the voltage leakage that occurs during each timestep. $v=v-v/2^{leak}$
```python
N1 = LIF_neuron(threshold = 3, shift = 2, leak = 1)
```
## Defining the Axons Dictionary
- axons represent incoming synapses to the network
- each axon has one or more postsynaptic neurons
- user's can manually send spikes over axons at each timestep
```python
axons = {'alpha': [('a', 3),('c', 2)],
             'beta': [('b', 3)]}
```
## Defining the Connections Dictionary
- connections defines the neurons in the network and the synapses between them
- each neuron may have synapses to zero, one, or many postsynaptic neurons
- keys in the connections and axons dictionaries must be mutually exclusive
```python
connections = {'a': [('b', 1), ('d', 2)],
                   'b': [],
                   'c': [],
                   'd': [('c', 1)]}
```
## Defining the Outputs List
- outputs defines the neurons in the network the user wishes to receive spikes from
- each element in the list is the key of a neuron in the connections dictionary
```python
outputs = ['a', 'b']
```
# Initializing a Network
- a CRI_network object must be constructed using the previously defined dictionaries and list
```python
network = CRI_network(axons=axons,connections=connections,config=config,outputs=outputs)
```
# Running a Timestep
- the *.step()* method executes a single timestep
- inputs may be provided at each timestep
  - inputs take the form of a list of axons to send spikes over at the given timestep
- a list of spikes is returned
- the *membranePotential* parameter may be set to *True* to return membrane potentials for all neurons in the network
```python
inputs = ['alpha','beta']
currSpikes = network.step(inputs)
# Alternative
potentials, currSpikes = network.step(inputs, membranePotential=True)
```
# Updating Synapses
- network topologies are frozen at object creation
- however the weights of existing synapses may be altered
```python
currWeight = network.read_synapse('a', 'b')
network.write_synapse('a', 'b', 2)
```