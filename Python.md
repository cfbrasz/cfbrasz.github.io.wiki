Python is a powerful language that is very similar to MATLAB but completely open-source (free to download). The main tasks I use it for are analysis, post-processing, and plotting of data; image processing; and numerical analysis (solution of differential or integral equations).

## Comparison to Matlab
See [http://www.pyzo.org/python_vs_matlab.html](http://www.pyzo.org/python_vs_matlab.html) and [https://stackoverflow.com/questions/5214369/python-vs-matlab](https://stackoverflow.com/questions/5214369/python-vs-matlab) for some discussions of the differences.

A major difference of Python from Matlab is that in Python, you have to install the packages you need to do various tasks. Matlab does have extra packages as well that they call Toolboxes, but the base level of Matlab is equivalent to having NumPy, SciPy, Matplotlib, and Scikit-image installed (maybe some others too).

[http://mathesaurus.sourceforge.net/matlab-numpy.html](http://mathesaurus.sourceforge.net/matlab-numpy.html) gives explicit conversions of Matlab commands to NumPy equivalents. Keep in mind that Python arrays start at index 0, while Matlab arrays start at index 1.

Matlab also comes with a nice user-friendly GUI that makes debugging easy -- it's very easy to set breakpoints and check the values of arrays and matrices. In Python, I don't use an IDE with a GUI, but rather just a simple text editor (I use GVim, which also has a decent learning curve but is efficient once you get used to it) to save my scripts and a terminal window to run them. [pdb](https://docs.python.org/3/library/pdb.html) is a simple command-line debugger that you can use to set breakpoints and examine your code step-by-step when simple print statements aren't as effective or efficient in debugging. I'm sure you can find a GUI for debugging Python code as well but I haven't found it necessary.

## Installation

(These notes may be dated, and instructions from the actual websites should override any advice here.)

You can download Python from the website, but installing from the command line is recommended. It will also be easiest in Linux (I use Ubuntu) or on a Mac, though you can get the same terminal in Windows with cygwin (or use a virtual machine to get Ubuntu from within Windows).

Python has two versions that have been developed in parallel which are not completely compatible, 2 and 3, and eventually (2020?), 2 will stop being supported. If you're starting fresh, you should learn Python 3. (I still use Python 2.7.) In Ubuntu, the command
<code>sudo apt install python3</code>
or
<code>sudo apt install python2.7</code>
will install the respective Python version. (The main difference I've seen is that print statements need () in 3.)

### Packages to install

I like using [pip](https://pypi.org/project/pip/) to install Python packages. They tend to be more up-to-date than the default packages in the package manager, and it looks like it's now included with Python 3. Install it with:

<code>sudo apt install python-pip</code>

Anaconda is another option. Anaconda is a prepackaged set of Python packages that uses the conda package management system. One perk is that Anaconda (and the lite [miniconda](https://conda.io/miniconda.html)) is available for [download](https://www.anaconda.com/download/) on all major operating systems. The usage of conda is similar to pip and a quick overview can be seen with <code>conda -h</code> after installation.

### [NumPy](http://www.numpy.org/) and [SciPy](https://www.scipy.org/index.html)
Packages for scientific computing, needed for pretty much anything using arrays or matrices. NumPy is the base level that contains all the data structures and SciPy provides higher level algorithms on the data structures (like smoothing).

Install them both with
<code>pip install scipy</code>,
as SciPy requires NumPy and will install it automatically.

(Note: I had to use <code>sudo</code> to get <code>pip</code> to install packages on my machines, though you should be able to install it so that <code>sudo</code> isn't required.)

### [Matplotlib](https://matplotlib.org/)
Make publication-quality plots. Install with
<code>pip install matplotlib</code>

### [Scikit-image](https://scikit-image.org/)
Image processing -- see the [tutorial](http://scikit-image.org/docs/dev/user_guide/tutorial_segmentation.html) for a good example of segmentation.

I installed it with <code>sudo pip install -U scikit-image</code>

You might also find [OpenCV](https://opencv.org/) better suits your needs. (I haven't used it yet but it seems to have more [tutorials](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html) at least.)

## [ipython](https://ipython.org/)
An interactive environment for running python. Install with <code>pip install ipython</code> and run by calling <code>ipython</code> at the command line. I like to have an instance of <code>ipython</code> running while I'm writing scripts so that I can check syntax of functions quickly and try small examples of what I want to code.

For example, to check the syntax of the <code>errorbar</code> function in matplotlib, in ipython I would enter

<code>import matplotlib.pyplot as plt</code>

<code>help(plt.errorbar)</code>

The terminal window then shows a help screen with the syntax and examples, and you can scroll through it with arrow keys, space bar, or Vim key bindings, and once you're done you hit Q to exit.

What I just described could also be done in a regular interactive Python shell (that you start with <code>python</code> instead of <code>ipython</code>), but using <code>ipython</code> adds some color and has other advantages.

## IDEs
An IDE (or Integrated Development Environment) can make migration from MATLAB to Python a bit friendlier. Basically, an IDE is a software that brings together a few tools to make writing code a bit easier (often including a file explorer, syntax highlighting text editor, and console). Two popular IDEs for Python are [Spyder](https://www.spyder-ide.org/) and [Pyzo](http://www.pyzo.org/start.html#step-1-install-the-pyzo-ide).

# Usage
Depending on your experience with Matlab or other programming languages, doing some tutorials would be a good way to start. Here are some that look good:

[General Python tutorial (good to start with)](https://docs.python.org/3/tutorial/)

[NumPy tutorial](https://docs.scipy.org/doc/numpy/user/quickstart.html) 

[Scikit-image segmentation tutorial](http://scikit-image.org/docs/dev/user_guide/tutorial_segmentation.html) or [OpenCV tutorials](https://opencv-python-tutroals.readthedocs.io/en/latest/py_tutorials/py_tutorials.html)

I put together a short example of image segmentation following the Scikit-image tutorial (and using background subtraction) with images of rising bubbles. This can be found in the shared drive under software_projects/image_segmentation_bubbles/. Most of the image processing is in convertToBinary.py (combineBinaryImages.py just combines the images to make a probability distribution image), and you can see what the image looks like after each step in the processingSteps folder. (If image uploading is added, I could add the images here.)

This example also shows how the particle tracking package [trackPy](https://soft-matter.github.io/trackpy/v0.3.2/) can be used to take binary images and extract and plot bubble trajectories from them, using extractTrajectories.py and processTrajectories.py, respectively.

## Code snippets
Here are some potentially useful pieces of code:

### Optional arguments for a script
<code>sys.argv</code> is an array of arguments passed to the terminal when the script is called, with the first element being the name of the script itself.
```
import sys
value = 13 # a default value
args = sys.argv
if len(args) > 1:
  value = int(args[1])
print value**2
```
If you save this as square.py and run it as <code>python square.py</code>, it will print 169 (13 squared), but if you run it as <code>python square.py 15</code>, it will print 225 (15 squared).

### Creating folders
Python can often replace terminal commands, and the command <code>mkdir</code> for creating new directories is a good one to put in scripts when you want to organize output like images or data files. The syntax to do this (without causing an error if one already exists) is: 
```
import os
def mkdir_if_needed(f):    
  if not os.path.exists(f):
    os.makedirs(f)
mkdir_if_needed('testDirectory')
```
You can put this function and others you might use often in a file called <code>utils.py</code> and call <code>import utils</code> at the top of your script so that you can just call <code>utils.mkdir_if_needed('testDirectory')</code> without having to define the function in every script you write. The file <code>utils.py</code> has to be in the same directory as the script you're importing it into though, or you have to [add it to your path at runtime](https://stackoverflow.com/questions/4383571/importing-files-from-different-folder).

### LaTeX in matplotlib
You can use LaTeX formatting in your figure labels (axes, legend, etc.) by including $ for math mode:
```
import numpy as np
import matplotlib.pyplot as plt
# These are standard shorthands to import numpy and matplotlib by
from matplotlib import rc
rc('text', usetex=True) # Needed to use LaTeX
pi = np.pi
theta = np.linspace(0, 2*pi, 100) # Linearly spaced array between 0 and 2*pi
theta_deg = theta*180/(2*pi)
fig = plt.figure()
plt.plot(theta_deg, np.sin(theta), label=r'The curve $f(\theta) = \sin(\theta)$')
# I only write "the curve" to show how the default font for regular text looks
plt.plot(theta_deg, np.cos(theta), label=r'$f(\theta) = \cos(\theta)$')
plt.xlabel(r'$\theta$ ($^\circ$)')
# the initial r is needed to avoid interpreting \t as a tab character and it is safest to include this r when dealing with LaTeX strings
plt.ylabel(r'$f(\theta)$')
plt.legend()
#plt.show() # Uncomment to have Python create an interactive window instead of saving to a file
plotTitle = 'Sine_degrees'
plt.savefig(plotTitle + '.png', format='png', dpi=300, bbox_inches='tight')
#bbox_inches='tight' removes unnecessary whitespace around plot
```

### Publication-quality figures
The default fonts look decent enough, but to match the styles of most journals, a Sans-serif font for numbers and font like Helvetica work well. Sans-serif fonts will also be easier to read in presentations. You can get these by inserting
```
params = {'text.latex.preamble': [r'\usepackage{helvet}', r'\usepackage{siunitx}', 
  r'\usepackage{sfmath}', r'\sisetup{detect-family = true}',
  r'\usepackage{amsmath}']}
plt.rcParams.update(params)
```
at the top of your script. <code>siunitx</code> also allows you to get the upright mu character for the micro prefix in the form <code>label=r'$x=\SI{50}{\micro\meter}'$</code>.

You'll also want eps files rather than png files for your plots to be vector files. You might also want svg if you need to add anything in Inkscape. You can get alternative formats with
```
saveEPS=1 # Pick which format to output with saveEPS
if saveEPS == 1:
  fmt='eps'
elif saveEPS == 2:
  fmt='svg'
plt.savefig(plotTitle + '.' + fmt, format=fmt, bbox_inches='tight')
```

Finally, the default figure size makes fonts relatively small and hard to see. For both presentations and publications, a pretty good typical figure size to use is (4,3), and it is set with
```
figsz=(4,3)
fig = plt.figure(figsize=figsz)
```

### Custom ticks and labels

Customize tick locations with `plt.xticks` or `ax.set_xticks`, and set the labels with `ax.set_xticklabels`. Use `minor=True` as needed.

```
# Plot days with dates as tick labels
# t given in hours, use 4 minor ticks per day
dayTicks=np.arange(0, tMax, 24)
minorTicks=np.arange(0, tMax, 6)
dayTicksStrs=['10-03', '10-04', '10-05']
plt.xticks(dayTicks)
ax.set_xticklabels(dayTicksStrs)
ax.set_xticks(minorTicks, minor=True)
```

#### Tick formatters (Useful for log scales)

When plotting on a log scale over a short range, it may be nicer to switch to a scalar formatter that displays normal numbers rather than just numbers as powers of 10.

First try: `ax.xaxis.set_major_formatter(plt.ScalarFormatter())` is good, but only gets the major ticks and gives unnecessary decimals for large numbers (ie 10.0, 100.0).

`ax.xaxis.set_major_formatter(plt.FormatStrFormatter('$%d$'))` works if you're always > 1.
 
Minor tick labels can be added similarly with (for example) `ax.xaxis.set_minor_formatter(plt.ScalarFormatter())`, but they will likely get crowded around 8, 9, 10 of any decade.

You can try manually setting the tick labels you want with
```
minorTickLabels = ['0.3', '0.4', '', '0.6', '', '0.8', '', '2']
ax.xaxis.set_minor_formatter(plt.FixedFormatter(minorTickLabels))
```
but be aware that more ticks are included than just those visible in the final plot. Use `print(ax.get_xticks(minor=True))` to see what values are considered.

The best option is to use `FuncFormatter`, where your function can specify which ticks to exclude:
```
def format_func(value, tick_number):
  # Formatting tick values to be integers if > 1, hiding values called out
  hideValues = [0.5, 0.7, 0.9, 9]
  ignoreTick = np.isclose(value, hideValues).any()
  if ignoreTick:
    return ""
  else:
    return "$%g$" % value

...

ax.xaxis.set_minor_formatter(plt.FuncFormatter(format_func))
ax.xaxis.set_major_formatter(plt.FuncFormatter(format_func))
```
You could also use a `lambda` function with a third argument specifying values to hide.

Turn off ticks with
```
from matplotlib import ticker
...
ax.xaxis.set_major_formatter(ticker.NullFormatter())
```


More helpful examples: https://jakevdp.github.io/PythonDataScienceHandbook/04.10-customizing-ticks.html

### Plot colors

Sequential colors can be used to indicate an extra variable (time or distance, say) on a plot that would otherwise be lost by the default color cycle. One way to set them is
```
# Plotting n curves
colorCycle = [plt.cm.viridis(i) for i in np.linspace(0, 1, n)]
fig = plt.figure()
ax = plt.gca()
ax.set_prop_cycle('color', colorCycle)
# Plot curves in order with for loop
```
Alternatively, you can get more control by setting each color in the for loop:
```
for i in range(n):
  col = plt.cm.viridis(i/(n-1))
  plt.plot(x, f[i,:], c=col)
```
Other colormaps I've used are `CMRmap` and `jet`.

### Equal aspect ratio

Using `plt.gca().axis('equal')` gave me trouble when trying to set x and y limits after it (they weren't enforced, leaving white space that depends on the figure size), so the option that worked for me was:
```
fig = plt.figure(figsize=figsz)
ax = fig.add_subplot(111, aspect='equal')
```

### Matplotlib warning message

Running the Ubuntu terminal within Windows 10, whenever I save a figure I get an annoying warning message
```
/home/frederik/.local/lib/python3.6/site-packages/matplotlib/backends/backend_gtk3.py:197: Warning: Source ID 3 was not 
found when attempting to remove it
  GLib.source_remove(self._idle_draw_id)
```

I turned this off in a naive way by commenting out lines 196 and 197 in that backend_gtk3.py file:
```
 193     def destroy(self):
 194         #Gtk.DrawingArea.destroy(self)
 195         self.close_event()
 196         #if self._idle_draw_id != 0:
 197         #    GLib.source_remove(self._idle_draw_id)
```
Perhaps a different backend is doing the plotting because it's Ubuntu in Windows? Hopefully this doesn't mess anything else up but I'll keep that for now. Note that I'm running Python 3.6 here.
