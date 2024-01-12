# Loading BV and the default Genome

FEAGI is a system that allows for running Artificial Intelligence constructs that you designed. On this page we will go over the basic controls of the Brain Visualizer

_Note: This tutorial assumes you have an active instance of FEAGI with the playground running. You can self-host this following the instructions [here], or use our cloud solution [here]_

[TODO instructions for getting to BV from playground, load no genome]

<img src="https://github.com/feagi/feagi/assets/127231771/c27e0d3b-1880-4e58-8be4-1b5b2d1a2a9e" width=100% height=100%>
<br/><br/>
On the top left, you will find the FEAGI toolbar:<br/>

<img src="https://github.com/feagi/feagi/assets/127231771/f0d73389-22ea-410a-9e4f-56ddc410671e" width=50% height=50%>
<br/><br/>

Clicking on the right triangle will expand a menu with some additional information and settings::<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/9317b532-45bf-4b4f-a4a7-6a298b63a579" width=50% height=50%>

You can mouse over the System Health boxes and see they are all greyed out, indicating that FEAGI is not operating. This is because we have not loaded a **Genome**
- A Genome is essentially the save file for your AI model. Any changes that you (or FEAGI itself) do to your AI model will be reflected in the Genome

<br/>
Lets go to the top left, go to 'Genomes' and load the 'Default' Genome:<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/0df60441-2b77-442c-8555-d03c8e7f647e" width=30% height=30%>

<br/><br/>
And with that, we can see our system health is now in the green, and we see we have now loaded some cortical structures!
<img src="https://github.com/feagi/feagi/assets/127231771/0a4cd5c6-c520-4def-9633-c5f09bb3f25c" width=100% height=100%>


# Using the FEAGI Toolbar

## Understanding the Views

The View you are currently in with the 3D environment is called the **Brain Monitor** (BM), which allows visualizing cortical areas as 3D structures, and neuronal activity is illustrated within the geometry

To control the 3D camera, drag the left mouse button to pan and the right mouse button to rotate. You can use your scroll wheel to move back and forth, and while holding a mouse button, can use your WASD keys to move around as well

Click the change view button, and click the top option (the 3 boxes connected with lines)<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/c9e79327-b7ae-4ca1-b4b6-5371e12d32ab" width=10% height=50%>

This opens up an alternative view of the same Genome, known as the **Circuit Builder** (CB), which allows you to easily visualize and create connections between cortical areas with ease:<br/>

<img src="https://github.com/feagi/feagi/assets/127231771/877aa06b-a5fa-478f-9fe8-2745655411a3b" width=100% height=100%>

You can zoom in and out with the scroll wheel, and click the scroll wheel to pan.

You can also use the Change view button to swap between split screen modes of both the Brain Monitor and the Circuit builder at once. Keep in mind that this only changes the view, the genome loaded is consistent across both.

## Understanding FEAGI Concepts

There are certain terminologies that are critical to understand in order top properly utilize FEAGI

- **Cortical Areas**: These can be thought of as actual brain regions, or as populations of neurons. They can be configured with various properties to mimic various types of human neurons. in the Brain Visualizer, the BM shows these cortical areas as labeled rectangular prisms, where neuronal activity shows up as flashing of that neuron. The Circuit Builder visualizes these cortical areas as nodes that can be dragged around.
- **Morphologies**: The power of Cortical areas become apparent when they are connected together, however not all connections are the same. Morphologies can be thought as a preset of settings to apply to a connection between cortical areas. Thus, changing the morphology used in a  connection between 2 cortical areas, changes how the neurons in the 2 cortical areas are connected with each other.
> In addition, its important to know that a connection is directional, that a connection can be recursive (IE a cortical area can connect to itself), and that you can connect the same cortical areas multiple times, with different morphologies per connection if you wish).

## Edit an existing cortical area:

In the BM , click on Vision_C cortical area (the big square) to bring up the quick options menu. The name of the cortical area is at top. Click the spy glass to examine the properties of the cortical area:<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/5f7d23f3-68c8-4a4f-a061-13b2d10b3076" width=25% height=25%>

This brings up the Cortical Details window: <br/>
<img src="https://github.com/feagi/feagi/assets/127231771/7abf2567-5e12-4bdc-bc4b-5c75566bf416" width=50% height=50%>

Here you can change the name of the cortical area, its dimensions, and various properties of the neurons making up the area itself among the various sections. In addition, you can also see connecting cortical areas, and delete the cortical area from here as well

As practice, try changing the name of the cortical area, and click Apply Update to confirm the change.

## Creating a cortical area

The Brain Visualizer Toolbar gives us various tools to complete certain tasks. To create a cortical area, click the Cortical Areas button on the Left, which brings up a window listing all cortical areas. Click the button marked "Add Cortical Area":<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/9b01aeb1-e7dc-41c6-bfcf-0cead67bddf9" width=50% height=50%>

Here you can create a Cortical Area of various types:<br/>
<img src="https://github.com/feagi/feagi/assets/127231771/3ea5a944-0dab-4d75-b2d0-bc838686fc8b" width=50% height=50%>

For the sake of this exercise, lets create an interconnect cortical area, name it "test", and set the dimensions and coordinates as defined above. As you can see, a green preview appears to show where the cortical area will go. Once done, click Create Cortical Area!

## Create a morphology

Before connecting our new cortical area to anything, we will need to have a morphology to define the connection with. While there are many built in types morphological already in the default genome, for the sake of this exercise lets create our own.

On the Brain Visualizer toolbar, click "Connectivity Rules" to bring up the Morphology Manager.
<img src="https://github.com/feagi/feagi/assets/127231771/d1dcb7fa-c80f-480c-8122-df0c28adca99" width=50% height=50%>

The Morphology Manager lets us see all the morphologies currently in the genome, where they are used, and allows us to edit them or delete them. By clicking "Define New Morphology" we can also create them. Click the button on the top left.
<img src="https://github.com/feagi/feagi/assets/127231771/879a3db7-ad29-4619-bd85-7d13e15bde7a" width=50% height=50%>


