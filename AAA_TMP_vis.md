## 6.2. Interactive Causal BrainMovie3D

The Interactive Causal BrainMovie3D (Mullen and Delorme et al, 2010;
Delorme, 2005) is a way of visualizing brain network activity across
time, frequency and anatomical location in the form of an anatomically
localized directed graph. Directed graphs (graphical models) are
powerful constructs for representing causal network structure (Pearl,
2000; Eichler, 2006a). Graph-theoretic measures are being increasing
used to study brain network organization (Bullmore and Sporns, 2009).
The BrainMovie3D provides a way to interactively explore multiple
dimensions of source-domain network dynamics and graph structure in an
intuitive and aesthetically pleasing manner.


To begin, let’s bring up the BrainMovie3D GUI by selecting **SIFT > Visualization > Causal BrainMovie3D** (if you experience problems with the GUI, use the command line calls at the end of this section). The command-line analogue is

```matlab
 pop_vis_causalBrainMovie3D(EEG);
```


You should now be presented with a control panel similar to that shown
below. This GUI has the most options of any thus far, and we
will, again, only explore a small subset of the options for this
example. The Help Pane (and some adventurous exploration) should allow
the user to deduce the function of many of the remaining options.


One of the interesting features of the BrainMovie is the ability to
modulate the color and size of nodes based on graph-theoretic measures
such as inflow/outflow, indegree/outdegree, causal flow, causal density,
asymmetry ratio, and other such quantities (Seth, 2005; Bullmore and
Sporns, 2009). This is achieved through the **NodeColorMapping**, and
**NodeSizeMapping** properties. Below is a list of option we have used
to generate the plots on this page.

<table>
<tbody>
<tr class="odd">
<td><p>Measure</p></td>
<td><p>Description</p></td>
</tr>
<tr class="even">
<td><p><strong>Outflow</strong></p></td>
<td><p>Sum connectivity strengths over outgoing edges</p></td>
</tr>
<tr class="odd">
<td><p><strong>Inflow</strong></p></td>
<td><p>Sum connectivity strength over incoming edges</p></td>
</tr>
<tr class="even">
<td><p><strong>Casual Flow</strong></p></td>
<td><p><em>Outflow</em> - <em>Inflow</em></p></td>
</tr>
<tr class="odd">
<td><p><strong>Outdegree</strong></p></td>
<td><p>Number of significant outgoing edges</p></td>
</tr>
<tr class="even">
<td><p><strong>Indegree</strong></p></td>
<td><p>Number of significant incoming edges</p></td>
</tr>
<tr class="odd">
<td><p><strong>Casual Degree</strong></p></td>
<td><p><em>Outdegree</em> - <em>Indegree</em></p></td>
</tr>
<tr class="even">
<td><p><strong>Asymmetry Ratio</strong></p></td>
<td><p><img src="https://latex.codecogs.com/svg.latex?AR=\frac{Outflow-Inflow}{Inflow+Outflow}"><br /><img src="https://latex.codecogs.com/svg.latex?-1~\le AR~\le 1"><br /><em>AR</em> = -1 indicates all connectivity related to that node is inflowing (a causal sink)<br />
<em>AR</em> = +1 indicates all connectivity related to that node is outflowing (a causal source)<br />
<em>AR</em> = 0 indicates either balanced flow or no significant flow</p></td>
</tr>
</tbody>
</table>



Let’s begin by starting with the default options and setting the
remaining options as shown in the GUI and the table below:




<table>
<tbody>
<tr class="odd">
<td><p>Option</p></td>
<td><p>Value</p></td>
<td><p>Description</p></td>
</tr>
<tr class="even">
<td><p><strong>ConnectivityMethod</strong></p></td>
<td><p><strong>dDTF08</strong></p></td>
<td><p>Which connectivity measure to use</p></td>
</tr>
<tr class="odd">
<td><p><strong>FrequenciesToCollapse</strong></p></td>
<td><p><strong>4:7</strong></p></td>
<td><p>Collapse frequencies across the theta range</p></td>
</tr>
<tr class="even">
<td><p><strong>FreqCollapseMethod</strong></p></td>
<td><p><strong>Integrate</strong></p></td>
<td><p>Which method to use to collapse frequencies?<br />
<em>Integrate</em>: integrate over the selected frequencies<br />
<em>Mean</em>: take the mean over frequencies<br />
<em>Max</em>: take the maximum<br />
<em>Peak</em>: return the peak value over frequencies (a monotonically increasing or decreasing sequence does not have a peak)</p></td>
</tr>
<tr class="odd">
<td><p><strong>EdgeColorMapping</strong></p></td>
<td><p><strong>Connectivity</strong></p></td>
<td><p>The color of the edges will be mapped to connectivity strength (amount of information flow along that edge). Red = high connectivity, Green = low connectivity.</p></td>
</tr>
<tr class="even">
<td><p><strong>EdgeSizeMapping</strong></p></td>
<td><p><strong>ConnMagnitude</strong></p></td>
<td><p>The size of edges of the graph (connecting “arrows”) will be mapped to connectivity magnitude (absolute value of connectivity strength, useful if there are negative values as with event-related (baselined) or between-condition analysis)</p></td>
</tr>
<tr class="odd">
<td><p><strong>NodeColorMapping</strong></p></td>
<td><p><strong>AsymmetryRatio</strong></p></td>
<td><p>The color of a node (source) will be mapped to the asymmetry ratio of connectivity for that source. Red = causal source, Blue = causal sink. Green = balanced flow</p></td>
</tr>
<tr class="even">
<td><p><strong>NodeSizeMapping</strong></p></td>
<td><p><strong>Outflow</strong></p></td>
<td><p>The size of a node will be mapped to the amount of information outflow from the source</p></td>
</tr>
<tr class="odd">
<td><p><strong>FooterPanelDisplaySpec</strong></p></td>
<td><p><strong>ICA_ERPenvelope</strong></p></td>
<td><p>This configures the footer panel at the bottom of the brainmovie. Here, we have chosen to display the ERP envelope of some back-projected components</p></td>
</tr>
<tr class="even">
<td><blockquote>
<p><strong>icaenvelopevars</strong></p>
</blockquote></td>
<td><p><strong>1</strong></p></td>
<td><p>Backproject the ERP of IC8 (ACC), which is the first component on the list</p></td>
</tr>
<tr class="odd">
<td><blockquote>
<p><strong>backprojectedchans</strong></p>
</blockquote></td>
<td><p><strong>B1;</strong></p></td>
<td><p>… and compute the envelope only for channel B1 (FCz)</p></td>
</tr>
<tr class="even">
<td><p><strong>RotationPath3d</strong></p></td>
<td><p><strong>automatic</strong></p></td>
<td><p>This creates an automatic rotation of the brainmovie when we create the final movie</p></td>
</tr>
<tr class="odd">
<td><p><strong>ProjectGraphOnMRI</strong></p></td>
<td><p><strong>on</strong></p></td>
<td><p>This projects the 3D directed graph onto the 2D anatomical slices</p></td>
</tr>
<tr class="even">
<td><p><strong>Thresholding</strong></p></td>
<td></td>
<td><p>If statistics are available, we can use them, otherwise, we get a rough sense of significance by applying simple percentile thresholding</p></td>
</tr>
<tr class="odd">
<td><p><strong>PercentileThreshold</strong></p></td>
<td><p><strong>0.05</strong></p></td>
<td><p>We will only render the top 5% of all connections across all time</p></td>
</tr>
</tbody>
</table>



A useful feature of the Control Panel is that we can **Preview frames**
from the brainmovie before committing to render the movie. You can also
save these preview frames, allowing an easy way to create a network image
for any desired time point. Now that we have configured our options, go
ahead and click on the scrollbar in the **Preview BrainMovie** panel. It
may take a second or two for the brainmovie to render, so be patient and
don’t click multiple times in rapid succession. If you have graphics
problems, try setting the **UseOpenGL** option to **''off**''. If you
move the slider to approximately -0.2 seconds (200 ms before the button
press) you should see a figure similar to the figure below. We are looking at a
3D rendering of the brain of this subject derived from MRI images. To be
precise, here we have coregistered (warped) this subject’s electrode
montage to the 4-shell spherical head model corresponding to the
Montreal Neurological Institute (MNI) average brain. This accounts for
the low-resolution of the MRIs (and much of the error in the dipole
localization). If individual MRIs are available for the subject, an
individualized head model can be constructed. The outline of the
cerebral spinal fluid (CSF) is rendered translucently
(**RenderCorticalSurface** option) to show us the outline of the
cortical surface. As described in the section above, node and edge color
and size are modulated by one or more network or graph-theoretic
measures. Since we have mapped outflow to NodeColor and AsymmetryRatio
to NodeSize we can immediately see that IC8 (big red ball in center) is
a causal source hub here, driving many other brain areas in the theta
frequency band. Note the backprojected ERP from IC8 at the bottom of the
screen shows a sharp negativity around 40 ms followed by a late positive
complex at around 350-400 ms. This is the well-known ERN potential known
to be associated with error-processing. Try scrolling to the time point
corresponding to the negative peak of the ERN (40 ms) and see what
happens to the network (particularly IC 8). Try rotating the graph to
examine it from different angles. Try scrolling through various stages
of the epoch and exploring different mappings for node and edge color
and size.



![700px](images/SIFTfig24.jpg )

*Figure caption. The Interactive BrainMovie3D Control Panel.*

![Image:images/SIFTfig25.jpg](images/SIFTfig25.jpg )

*Figure caption. A frame of the interactive BrainMovie3D at -0.2 seconds (-200 ms) relative to the event.*



When you are ready, specify an output folder and format under
**OutputFormat > ImageOutputDirectory** and click **MakeMovie!** All frames of the movie will now be rendered and saved to disk.
This may take a while so you might want to pull out that Yoga mat again
(you can also choose a narrower **MovieTimeRange** if you don’t want to
wait around). If you selected **BrainMovieOption > Visibility = *On*** then you should see each frame rendered on your
display. Setting visibility to off will replace the on-screen rendering
with a progress bar, which should speed up the movie-making process.


Now that we’ve made our movie, let’s take a look at some of our frames.
The figure below shows three of these frames, corresponding to the start (-523
ms), middle (40 ms), and end (606 ms) of our button-press task. Note
that at the start of the epoch, the network is initially quiescent, with
some weak communication between sources in or near anterior rostral ACC
(RCZa; IC 11) and supplementary motor area (SMA/preSMA; IC 38).


Moving to the time just following the button-press event (center frame)
we see that now IC8, located in posterior ACC (RCZp/CCZ), has become a
central causal hub, exerting significant influence on several areas of
the network, but particularly posterior parietal cortex (IC13) and RCZa.
There is some bidirectional flow, but the flux is largely outward from
IC8, as indicated by the red hue of the node (indicating large positive
asymmetry ratio). Note that this corresponds precisely to the negative
peak of the ERN. However, we *are not* modeling dependencies in the
event-locked ERN itself (which is an ERP and subtracted during ensemble
normalization) but rather in the ongoing oscillations *underlying* the
ERN complex.


Moving to the end of the epoch, around 606 ms, we see that the network
has almost returned to its initial decoupled state, and examining the
last frames of the movie will reveal the complete decoupling of IC8 from
the rest of the network. This panel seems to implicate RCZp/CCZ as some
sort of causal hub in a cortical network for error-processing. As noted
in subsection 1 of this page. this is entirely consistent with the theoretical (and
partly experimentally verified) role of RCZp/CCZ in error processing.



![Image:images/SIFTfig26.jpg](images/SIFTfig26.jpg )

*Figure caption. Three frames of a causal
BrainMovie3D showing transient theta information flow during error
commission. The frames are correspond to -523 ms (left), 40 ms (center),
and 606 ms (right) relative to the button press (0 ms).*

We recommend downloading the **Brainmovie** EEGLAB plugin, as the brainmovie function of SIFT is outdated to save movies. The upgraded *brainmovie3d_causal* function of the brainmovie plugin will shadow the same function in SIFT, so if you encounter any problem plotting brain movies in SIFT, remove the Brainmovie plugin.

As for other SIFT graphic interfaces, depending on the MATLAB version you are using, changing some options may cause the GUI to crash. In this case, we recommend using the command line. For example, this will generate a movie with automatic rotation and save it in an MP4 file (requires the recently updated **Brainmovie** EEGLAB plugin).

```matlab
pop_vis_causalBrainMovie3D(EEG(1), 'nogui', 'BrainMovieOptions', ...
                    {'outputFormat' {'MovieOutputFilename' 'mymovie.mp4'} ...
                    'rotationpath3d' {'AngleFactor' 1 'PhaseFactor' 0.75}});
```

It is left as an exercise to the reader to do the following:

1.  Try creating brainmovies for other frequency bands (e.g., delta).
    What is different between the evolution of the delta-band cortical
    network and the theta-band network? You can even have brainmovie
    find the peaks over some frequency range (e.g., 2-9 Hz) and map the
    peak frequency onto edge color to color-code different
    frequency-specific sub-networks (Hint: examine the
    FreqCollapseMethod and EdgeColorMapping properties).

2.  Select both *RespWrong* and *RespCorr* datasets and create
    TimeFrequencyGrid images and BrainMovies for the between-condition
    differences (if more than one datasets is selected TimeFrequencyGrid
    and BrainMovie3D automatically assume you want to examine the
    between-condition difference. Is there more theta-band information
    flow from RCZp during error commission than during correct button
    presses? What about the delta band?

