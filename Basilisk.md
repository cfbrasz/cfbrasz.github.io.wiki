[Basilisk](http://basilisk.fr/) is a more general PDE solver than Gerris, written in a more modular manner that makes it easier to get into the source code. At this point (Summer 2019) it seems to be able to do pretty much everything Gerris can do, though complex solid boundaries may still have issues ([incompatible with MPI](http://basilisk.fr/src/COMPATIBILITY), for example). For 3D simulations of a bubble rising beneath an angled wall (and either bouncing or sliding), Gerris did not work well, but switching to Basilisk proved successful. Also, the mailing list is much more active than the one for Gerris.

### Installation
The [installation](http://basilisk.fr/src/INSTALL) page has good instructions for installing Basilisk with darcs. If you're using Windows, you should probably use a Linux virtual machine (say Ubuntu). To visualize your results with bview, you'll also need to [install OpenGL libraries](http://basilisk.fr/src/gl/INSTALL) and then [compile bview](http://basilisk.fr/src/bview-server.c).

I've installed Basilisk and added some examples to a VMware Player Virtual Machine (a modification of Mark's Ubuntu 18.04 minimal example) available on the Shared Drive at shared_drive/vm_backups/ in the "Ubuntu1804LTS_with_Basilisk" folder. So you should be able to copy that folder to your local machine and open it with VMware Player and run Basilisk right away, no installation needed.

### Getting started
The [tutorial](http://basilisk.fr/Tutorial) is a good place to start. From there, check the [examples](http://basilisk.fr/src/examples/README). In particular, the [rising bubble in 3D](http://basilisk.fr/src/examples/bubble.c) or [atomization of a pulsed liquid jet](http://basilisk.fr/src/examples/atomisation.c) are relevant interfacial flow examples.

I think these examples differ from how you might go about using simulations in research though. I find it helpful to regularly output "dump" files and visualize them using bview to see what's going on, whereas the examples are nicely written so you get everything you need by running it. (Also, generating image snapshots rather than just movies can be nice to have time values associated with them.) Therefore, I've made a sample script of a classic "dam break" test case, which is a two-phase flow with gravity in which a rectangle of liquid is initially stationary and supported by a dam that disappears at t=0 so the liquid flows out. This script and its outputs can be found at shared_drive/software_projects/Basilisk_examples/dam_break/ as well as in the Virtual Machine mentioned above. (See also [this dam break example](http://basilisk.fr/sandbox/M1EMN/Exemples/dambNS.c) someone shared in the Sandbox.)

A slightly more involved example can be found at shared_drive/software_projects/Basilisk_examples/axi_bubble_rise/ (or in the Virtual Machine). This one simulates a bubble that rises due to buoyancy until it impacts and bounces off a horizontal wall a few times before coming to rest. (The surface is perfectly wetting so the bubble does not dewet.) In this example, I extract the bubble interface and shear stress at the wall and use Python scripts to post-process the simulations.

### Compiling and running scripts
The [tutorial](http://basilisk.fr/Tutorial) introduces Makefiles that can be used to compile the .c Basilisk scripts into executable programs, but for the test cases (like the [rising bubble case](http://basilisk.fr/src/examples/bubble.c) that I modified to get my case of rising bubbles under inclined walls), calling
make bubble.3D.tst both compiles and runs the simulation (which I did not find documented very well).

I would recommend using Makefiles if you have the time to understand them (they have a Basilisk base Makefile that you start from or import), but I got lazy and would just call
 ```
qcc -O2 -fopenmp -Wall -grid=octree bubble_wall.c -o bubble_wall.3D -lm -lfb_osmesa -lGLU -lOSMesa -autolink
```
to compile bubble_wall.c into the executable bubble_wall.3D with OpenMP enabled (to run using all 10 cores of Savart).  I believe -lfb_osmesa -lGLU -lOSMesa are needed when including view.h to generate output images using bview automatically. Take out -fopenmp to compile a serial version of the program, which I needed for running on Marangoni or if I'm already running a simulation with OpenMP and want to run another simultaneously. On the Virtual Machine, I get Floating Point Exceptions (core dumps) when trying to run simulations serially, but with OpenMP they're fine.

Then to run the simulation, call
 ```
./bubble_wall.3D
```
or run a Bash script that calls it (I use runSim.sh or restartSim.sh in shared_drive/Projects/frederik_brasz/individual_rising_bubbles_shear_algae/Basilisk_scripts_analysis/)

To run with MPI (say on 8 cores), you can use
 ```
CC99='mpicc -std=c99' qcc -Wall -O2 -D_MPI=1 -grid=octree bubble_wall.c -o bubble_wall.3D_mpi -lm -lfb_osmesa -lGLU -lOSMesa -autolink
mpirun -np 8 ./bubble_wall.3D_mpi
```

But you have to be careful with outputting data to files when using MPI. (I was not successful in making my bubble_wall.c script compatible with MPI, though I didn't spend too much time on it and I'm sure it is possible.) Some relevant links:

[https://groups.google.com/forum/?hl=en#!searchin/basilisk-fr/output$20mpi|sort:date/basilisk-fr/82A0YU9TcdE/oTVYvz_6AAAJ](https://groups.google.com/forum/?hl=en#!searchin/basilisk-fr/output$20mpi|sort:date/basilisk-fr/82A0YU9TcdE/oTVYvz_6AAAJ)

[http://basilisk.fr/sandbox/jmf/faq#output-in-parallel-mpi](http://basilisk.fr/sandbox/jmf/faq#output-in-parallel-mpi)

[https://groups.google.com/forum/#!searchin/basilisk-fr/fault$20mpi|sort:date/basilisk-fr/NmKC6pbdHhA/8XNUYybRCQAJ](https://groups.google.com/forum/#!searchin/basilisk-fr/fault$20mpi|sort:date/basilisk-fr/NmKC6pbdHhA/8XNUYybRCQAJ)

### Basilisk View (bview)
[This page](http://basilisk.fr/src/bview) gives an example of the usage of bview. I find the easiest way to use bview is to load a particular dump file (say dump-005.50, corresponding to time t=5.5 in a 3D simulation) with a command like
 ```
bview3D dump-005.50 domainLevelZoom.bv
```
where domainLevelZoom.bv is a text file containing a set of commands for bview that you also could have typed at the command line. For example, it might look like
 ```
view (fov = 0.8, quat = {0,0,0,1}, tx = -0.0048, ty = -0.10, bg = {1,1,1}, width = 400, height = 800, samples = 1);
#box();
draw_vof("f");
cells ();
squares("level",min=5,max=15);
#squares("u.y", min = -0.2, max = 2.);
#save("snapshots/level_005.50.png")
```
The # comments lines out, and you can interact with bview with the mouse (click and drag to rotate, right click to pan, scroll wheel to zoom), or by editing the file and saving it. So you can uncomment things to quickly visualize in different ways. You can also write
 ```
save("domainLevelZoom.bv")
```
after changing the view to automatically get the new parameters in a file to reuse (though commented commands will be erased, so save a backup if needed). This is quite useful for 3D simulations to get some oblique angle of a bubble impacting a surface, say. (The 4 quat numbers are a quaternion that specify the viewing angle, and tx and ty translate the image in the x and y directions (relative to the camera, not the simulation domain).

See the dam break example at shared_drive/software_projects/Basilisk_examples/dam_break_example/ for a basic bview file. My 3D bview files used for bubble rise beneath an inclined wall and bursting of bubbles with a neighbor bubble can be found at shared_drive/Projects/frederik_brasz/individual_rising_bubbles_shear_algae/Basilisk_simulations/ and shared_drive/Projects/frederik_brasz/neighbor_bubble_jet_drops/Basilisk_simulations/. (They're kind of a mess.)

### Extracting interfaces
One can extract interface segments/facets from within bview with the command save("facets.gnu"), though this would be tedious to do if you want to track the interface over the whole simulation. A better option is to save them from within the Basilisk simulation script with the output_facets command, which could look something like
 ```
event snapshotInterface (t = 0; t <= MAXTIME; t += dtSave)
{
  char filename[200];
  sprintf (filename, "interfaces/%06.2f.gnu", t);
  FILE * fp = fopen (filename, "w");
  output_facets(f, fp);
  fclose(fp);
}
```

For 2D simulations, the Python script I wrote for Gerris simulations to connect interface segments into smooth curves should still apply (see the example at software_projects/Gerris_interface_extraction). For 3D simulations, what I've done is used a simple awk command to restrict the data to slices of interest. The format of the .gnu files is 3 columns for (x, y, z) values of vertices of facets of the interface, so I use the command
 ```
awk '{if (NF > 1 && sqrt(($3-'$zValue')^2) < '$threshold') print $1,$2,$3}' $tFmt.gnu > zSlice/$tFmt.gnu
```
in a Bash script where $zValue is the value of z that I want to restrict my interface points to be within $threshold of. awk gives an easy and fast way to keep only those lines that satisfy the criteria given (NF is the number of fields, and requiring NF > 1 just gets rid of black lines between lists of vertices). Note that $3 refers to the 3rd field on a line, which is the z value. (You could get x or y slices by checking $1 or $2 instead.) This command takes in a file $tFmt.gnu and outputs zSlice/$tFmt.gnu.

A fully fleshed out script I use to calculate x and z slices of a rising bubble interface using centroid positions that evolve in time can be found at shared_drive/Projects/frederik_brasz/individual_rising_bubbles_shear_algae/Basilisk_scripts_analysis/processInterfaceFiles.sh. A simpler one-line example is in processInterfaceFile.sh. These interface slices are then used plotInterface.py and plotShearStress.py (which overlays the interface slice with instantaneous shear stress maps).

The axi_bubble_rise example also extracts 2D interfaces, which are later plotted by interfacePlots.py.

### Post-processing dump files
While in an ideal world you could build in your visualization to your simulation scripts knowing exactly what you'll want, with simulations that can take days to run, I do quite a bit of post-processing of dump files to get visualizations I want rather than re-running simulations.

I initially followed advice from [this email thread](https://groups.google.com/forum/#!searchin/basilisk-fr/cat$20eof%7Csort:date/basilisk-fr/IBwaZpBwyYA/cuk64mwGBgAJ) and used Bash scripts of the form
 ```
for file in snapshot-*; do 
cat <<EOF 
restore ("$file"); 
clear(); 
draw_vof ("f");
# other bview commands here
save ("$file.png"); 
EOF
done | bview-server3D > /dev/null
```
but this EOF syntax was a bit cumbersome to me.

An alternative that I think works better is to create Basilisk C files that restore previously generated dump files and do whatever post-processing you desire there. You still compile them with the qcc syntax, but rather than running any fluid solver on them, you just load files in. The basic syntax is
 ```
float maxTime=100.;
// Other initializations

int main (int argc, char * argv[]) {
  if (argc > 1)
    maxTime = atof (argv[1]);
  // Other command line arguments
  run();
}

event init (t = 0) {
 for (float t2 = t0; t2 <= maxTime; t2 += dtC) {
    char name[200];
    sprintf (name, "dump-%06.2f", t2);
    if (!restore (file = name)) {
      printf ("Error: %s not found\n", name);
    } else {
      printf("t=%g\n", t2);
      view (fov = fov0, quat = {q1, q2, q3, q4}, tx = tx0, ty = ty0, bg = {bgVal,bgVal,bgVal}, width = wC, height = hC, samples = 4); 
      draw_vof("f");
      squares("level",min=5,max=levelWall);
      if (includeCells)
        cells ();
      sprintf (name, "%06.2f.png", t2);
      save(name); 
    }
  }
  return 1;
}
```
where all of the variables relevant to the bview settings can be specified as user inputs through a Bash script or initialized earlier in the Basilisk C file. The restore(file=name) command is what loads in the dump file.

Some examples I've used are in shared_drive/Projects/frederik_brasz/individual_rising_bubbles_shear_algae/Basilisk_simulations/: generate_images.c generates images of vorticity, refinement level, or wall shear stress that move with the bubble up the wall (shown in the videos at the bottom of http://cfbrasz.github.io/research.html); generate_images_fixed_camera.c generates similar images but without the camera moving.

These also let you extract data from the simulations in addition to generating snapshots. For example, extract_velocity_plane.c or extract_shear_stress.c output slices of velocity or shear stress with for loops and the locate function.

I compile these files the same way (or without openMP) and typically call them with Bash scripts that specify the parameters (and are located in shared_drive/Projects/frederik_brasz/individual_rising_bubbles_shear_algae/Basilisk_scripts_analysis/). For example, see sideViewImagesFixedView.sh and extractVelocityPlane.sh.

### Sandbox
Users are encouraged to share their work with the community and/or try things out in the [sandbox](http://basilisk.fr/sandbox/). You can get help on your problem by looking at what other people have done. [Antoon's sandbox](http://basilisk.fr/sandbox/Antoonvh/README) in particular is quite extensive, with tons of well-documented examples along with nice descriptions of how different parts of the code work.

To upload files to your own directory in the sandbox, [register for an account](http://basilisk.fr/_register?destination=http://basilisk.fr/sandbox/) and Stephane should make a folder for you. You then can log in and edit pages of the Wiki and upload files to your folder. Be sure to put sandbox/cfbrasz/filename when specifying the upload path (I accidentally uploaded to the base level of the website initially). You even can get run access and run cases by clicking Preview while editing the page (which I learned [from this discussion on the forum](https://groups.google.com/forum/#!searchin/basilisk-fr/How$20to$20run$20a$20case$20published$20in$20the$20sandbox%7Csort:date/basilisk-fr/vqbvGo0BRaE/mK_5LjnxLR4J)). (See also [these guidelines for contributing](http://basilisk.fr/src/Contributing), though that's more about fixes to the code.)

[My sandbox](http://basilisk.fr/sandbox/cfbrasz/) is currently quite empty (only 2 images related to a [bug report](http://basilisk.fr/sandbox/bugs/grid_view.c) I submitted, which I was able to fix myself after Stephane pointed me in the right direction), but I hope to add much of what I'm writing here there to hopefully help other Basilisk users.

### Location-dependent maximum refinement level
It was not straightforward to achieve higher mesh resolutions near the wall than away from it while still using the adaptive meshing of Basilisk. After checking the options Antoon lists at the bottom of [http://basilisk.fr/sandbox/Antoonvh/The_adaptive_wavelet_algirthm](http://basilisk.fr/sandbox/Antoonvh/The_adaptive_wavelet_algirthm), I followed [Cesar Pairetti's example](http://basilisk.fr/sandbox/pairetti/bag_mode/adapt_wavelet_limited.h), which amounted to modifying adapt_wavelet.h on about 4 lines, replacing p.maxlevel with cellMAX and defining cellMAX at the beginning of the foreach_cell loop to depend on a function of the coordinates that you provide as input. (The reason I didn't use Cesar's file directly is that the underlying adapt_wavelet.h file changed as Basilisk was updated, so I wanted to start from the most current version.) My version of adapt_wavelet_mod.h can be found along with a sample script using it and a README on the shared drive at shared_drive/software_projects/Basilisk_examples/location_dependent_mesh_adaptivity

