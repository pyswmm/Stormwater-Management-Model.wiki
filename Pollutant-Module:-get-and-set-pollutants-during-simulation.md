# 1.0 Summary

To address the limitations of SWMM's water quality module, SWMM's C
source code was modified to allow users to access and modify pollutant
concentrations during any routing time step of a simulation through
external tools like PySWMM.

# 2.0 Current Pollutant Process

The current pollutant process is quite complex. When `swmmrun()` is
called, it initializes three main processes:

1. it parses the relevant pollutant and treatment information from the SWMM input file ([2.1](#input));

2. it initializes all the relevant pollutant information ([2.2](#initial)); and

3. it runs pollutant related functions during the simulation ([2.3](#simulation)). Each of these three processes are explained below. We also direct the reader to a detailed flow chart [here](https://lucid.app/lucidchart/2c1092f9-19b6-4cec-8d7b-fbcf5e7758e0/view?page=0\textunderscore).

## 2.1 Input File

The following functions are called to parse the input file to get the
treatment equation.

1.  `swmmrun()` calls `swmmopen()`

2.  `swmmopen()` calls `projectreadInput()`

3.  `projectreadInput()` calls `inputreadData()`

4.  `inputreadData()` calls `parseLine()` which parses the treatment
    equation

## 2.2 Initialize

The following functions are called to initialize water quality states.

1.  `swmmrun()` calls `swmmstart()`

2.  `swmmstart()` calls `projinit()` and `routingopen()`

3.  `projinit()` initializes the internal states of all objects

    1.  Calls `linkinitState()` which initializes link's water quality
        states `Link[j].oldQual[p] = 0.0` and `Link[j].newQual[p] = 0.0`

    2.  Calls `nodeinitState()` which initializes node's water quality
        states `Node[j].oldQual[p] = 0.0` and `Node[j].newQual[p] = 0.0`

4.  `routingopen()` calls `treatmntopen()` and `qualroutinit()`

    1.  `treatmntopen()` allocates memory for commuting pollutant
        removals by treatment

    2.  `qualroutinit()` initializes water quality concentrations in all
        nodes (`Node[i].oldQual[p] = c; Node[i].newQual[p] = c`) and
        links (`Link[i].oldQual[p] = c; Link[i].newQual[p] = c`)

## 2.3 Simulation

The following functions are called during a simulation to handle
pollutants and pollutant treatment.

1.  `swmmrun()` calls `swmmstep()`

2.  `swmmstep()` calls `execRouting()`

3.  `execRouting()` calls `routingexec()`

4.  `routingexec()` calls the following functions:

    1.  `linksetOldQualState()` which replaces link's old water quality
        state values with new ones using the following code:
        `Link[j].oldQual[p]=Link[j].newQual[p]; Link[j].newQual[p] = 0.0`

    2.  `nodesetOldQualState()` which replaces nodes's old water quality
        state values with new ones using the following code:
        `Node[j].oldQual[p]=Node[j].newQual[p]; Node[j].newQual[p] = 0.0`

    3.  `qualroutexecute()` routes water quality constituents through
        the network over current time step by calling several functions.

5.  `qualroutexecute()` calls the following functions:

    1.  `findLinkQual()` which finds new quality in a link at the end of
        the current time step. Link quality is that of the upstream node
        when the link is not a conduit or is a dummy link. Otherwise, it
        calls several mass balance functions to calculate the link
        concentration which is set to `Link[i]/newQual[p] = c2`

    2.  `findNodeQual()` which finds new quality in a node with no
        storage volume. If there is no flow inot the node, then
        concentration is equal to mass inflow divided by node flow.
        Otherwise, the concentration is zero.

    3.  `findStorageQual()` calls several mass balance functions to
        calculate the concentration in a storage node which is set to
        `Node[j]/newQual[p] = c2`

    4.  `treatmnttreat()` which updates the pollutant concentrations at
        a node after treatment.

6.  `findLinkQual()` and `findNodeQual()` calls the following mass
    balance functions:

    1.  `massbaladdSeepageLoss()` which computes the mass balance
        accounting for seepage loss

    2.  `getReactedQual()` which applies 1st order reaction to a
        pollutant over a given timestep

    3.  `getMixedQual()` which finds pollutant concentration within a
        completely mixed reaction

    4.  `massbaladdToFinalStorage()` which adds mass remaining on dry
        surface to routing totals

7.  `treatmnttreat()` does the following:

    1.  Removal is zero if there is no treatment equation in the input
        file

    2.  Removal is zero if the inflow is zero

    3.  Otherwise, it evaluates the treatment expression to find R\[p\]
        by calling `getRemoval(p)`

        1.  `getRemoval(p)` which finds new quality in a node with no
            storage volume

    4.  It then updates the nodal concentrations and mass balances by
        calling `massbaladdReactedMass()` and sets
        `Node[j].newQual[p] = cOut`

        1.  `massbaladdReactedMass()` which adds mass reacted during the
            current time step to routing totals

## 2.4 Motivation for SWMM Water Quality Modifications

SWMM has some pollutant modeling limitations that must be addressed. The
water quality module is limited by the range of treatment measures that
can be modeled, specifically, limited nutrient treatment capabilities
inside storage nodes (e.g., basins, wetlands). SWMM cannot simulate
pollutant treatment inside links (e.g., conduits, channels) or pollutant
generation processes (e.g., resuspension, erosion) inside any stormwater
asset. Pollutant treatment cannot be turned on or off based on site
conditions or other parameters, requiring treatment to run for the
entire simulation. All of these constraints limit a user's ability to
model complex pollutant transformations, necessitating a more
generalizable and scalable approach.

# 3.0 Proposed Pollutant Process

Our idea is to extend the water quality modeling capabilities of SWMM by
providing an API that enables users to inject and modify the pollutant
in SWMM. We believe that this approach might be sustainable in the long
run rather than augmenting the pollutant treatment models provided in
SWMM. Through this API, users can read the inflow pollutant
concentration into a node or link, model the pollutant transformation in
a high-level programming language like Python, and set the computed
values back into the SWMM. This approach relies upon the existing
quality routing in SWMM's engine for transporting the pollutants through
the stormwater network.

Modeling pollutant transformations in Python enables us to leverage the
scientific computing stack to develop complex pollutant models. We plan
on releasing a Python package
[(*StormReactor*)](https://github.com/kLabUM/StormReactor) that builds
on the newly added *getters* and *setters* to provide an easy to use
toolkit for modeling pollutant transformations. *StormReactor* will
provide implementations of CSTR, erosion, and other established
pollutant transformation models for users to build on. We also plan on
submitting a pull request to PySWMM with the pollutant *getters* and
*setters* as well. *StormReactor* would then have PySWMM as a
dependency.

In terms of specific use cases, we have updated the pollutant
implementation in SWMM such that users can introduce pollutants in links
to model flow driven erosion in channels. In nodes, as alluded above,
users can model pollutant removal as a combination of reactors; this
would vital in pollutant based control of stormwater systems. More
details on the use case are provided in [4.0](#use).

In terms of implementation details, we introduced `extPollutFlag` in
nodes and links. This flag is pollutant and object (i.e., link or node)
specific. It enables users to control which pollutant they want to model
externally; the flag controls when SWMM skips its pollutant removal in
favor of external pollutant values. Externally set pollutant values are
accounted for in SWMM's mass balance functionality. In this
implementation, all the pollutants can be considered as internal, which
can be modified externally. More details on the code modifications are
provided in [3.1](#code).


## 3.1 Code Modifications

To address the limitations of SWMM's water quality module, we modified
SWMM's C source code. An overview of the changes include:

-   Added new pollutant-based variables to objects.h to enable external
    pollutant handling ([1](#tab:variables))

-   Allocate memory for the new pollutant-based variables in project.c

-   Added new getters to toolkitenums.h, toolkit.h, and toolkit.c to
    access pollutant-based variables
    ([2](#tab:gett))

-   Added new setters to toolkit.h and toolkit.c to set pollutant
    concentrations ([3.2.2](#setters), [3](#tab:sett))

-   Added `extPollutFlag` as a global variable in global.h and
    initialize it by setting `extPollutFlag = 0` in swmm5.c

-   Modified the functions `qualroutexecute()`, `findLinkQual()`,
    `findStorageQual()` in qualrout.c for external pollutant handling
    ([3.2.3](#qualrout))

-   Modified the function `treatmnttreat()` in treatmnt.c to enable
    external pollutant handling
    ([3.2.4](#treatment))

## 3.1.1 Variables

The following summarizes the variables and their type and description added in the SWMM source code.
* `extQual` (int): External Quality State: Container for storing pollutant value that user wants to set in the node or link.
* `extPollutFlag`(int): External Pollutant Flag: Flag that controls when the value in extQual is set in a node/link. If it is 0, pollutant is computed by native SWMM. When it is 1, pollutant in the node/link is set to the value in extQual.
* `hrt`(double): Hydraulic Retention Time: HRT (i.e., water age) in a node is computed by SWMM. This exposes the computed HRT to users.
* `inQual` (double): Inflow Quality State: Container for storing inflow quality state used in pollutant mass balance calculations.
* `reactorQual`(int): Concentration in the Mixed Reactor: Container for storing reactor concentration used in pollutant mass balance calculations.

_**NOTE**_: The pollutant-based variables added in SWMM's source code to enable external pollutant handling. All variables are defined in `object.h` except `extPollutFlag`, which is defined in `global.h`.

### 3.1.2 Getters

Three getters were added to toolkit.h, and toolkit.c in SWMM's source
code. Getters enable users to access pollutant-based variables outlined
in [2](#tab:gett). These
variables are defined in toolkitenums.h in SWMM's source code. They can
be obtained by calling the following functions:

-   `swmmgetNodePollut(int index, SMNodePollut type, double **pollutArray, int *length)`

    -   `index` refers to the index of the node in the SWMM input file

    -   `type` refers to the `SMNodePollut` property type code
        ([2](#tab:gett){reference-type="ref" reference="tab:gett"})

    -   `**pollutArray` and `*length` are not input parameters, they are
        the function output, which is an array of the pollutant data

-   `swmmgetNodeResult(int index, SMNodeResult type, double *result)`

    -   `index` refers to the index of the node in the SWMM input file

    -   `type` refers to the `SMNodeResult` property type code
        ([2](#tab:gett){reference-type="ref" reference="tab:gett"})

    -   `*result` is not an input parameter, it is the function output

-   `swmmgetLinkPollut(int index, SMLinkPollut type, double **pollutArray, int *length)`

    -   `index` refers to the index of the node in the SWMM input file

    -   `type` refers to the `SMLinkPollut` property type code
        ([2](#tab:gett))

    -   `**pollutArray` and `*length` are not input parameters, they are
        the function output, which is an array of the pollutant data

The following summarizes the getter functionality, specifically result property and description
  
- `SMNODEQUAL`: Get the current concentration in a node
- `SMNODECIN`: Get the inflow concentration in a node
- `SMNODEREACTORC`: Get the reactor concentration in a node
- `SMHRT`: the hydraulic residence time (hours) in a node
- `SMLINKQUAL`: Get the current concentration in a link
- `SMTOTALLOAD`: Get the total quality mass loading in a link
- `SMLINKREACTORC`: Get the reactor concentration in a link

_**NOTE**_: The pollutant-based variables that can be accessed by using the *getters* described in [3.2.1](#getters). These pollutant-based variables were added to `toolkitenums.h` in SWMM's source code.


### 3.1.3 Setters

Two pollutant concentration setters were added to toolkit.h and
toolkit.c in SWMM's source code ([3](#tab:sett)). The *setters* require several input parameters
as outlined in [3](#tab:sett). The *setters*, `swmmsetNodePollut` and
`swmmsetLinkPollut`, enable a user to set the pollutant concentration in
a node or link at any routing time step, respectively.

When a *setter* is called, SWMM does the following:

1.  changes the global variable `extPollutFlag` from 0 to 1.
    `extPollutFlag = 0` by default, meaning SWMM uses its traditional
    pollutant functionality. When `extPollutFlag = 1`, SWMM follows the
    external pollutant handling functionality as outlined in
    [3.2.3](#qualrout){reference-type="ref" reference="qualrout"} and
    [3.2.4](#treatment){reference-type="ref" reference="treatment"}.

2.  enacts the following depending on if it is a node or link *setter*:

    1.  node: sets
        `Node[index].extQual[pollutantindex] = pollutantvalue` and
        `Node[index].extPollutFlag[pollutantindex] = 1`, turning on the
        `extPollutFlag` for the specific pollutant in the specific node

    2.  link: sets
        `Link[index].extQual[pollutantindex] = pollutantvalue` and
        `Link[index].extPollutFlag[pollutantindex] = 1`, turning on the
        `extPollutFlag` for the specific pollutant in the specific link


- `swmmsetNodePollut`: Set the pollutant concentration in a node; index = Index of desired ID; pollutantindex = Index of desired; pollutant pollutantvalue = Value of the pollutant
- `swmmsetLinkPollut`: Set the pollutant concentration in a link; index = Index of the desired Link; ID type = SMLINKQUAL - Sets link's qual and allows accounting for loss and mixing calculation; pollutantindex = index of pollutant to set; pollutantvalue = concentration to set


_**NOTE**_: The *setters* added to toolkit.h and toolkit.c in SWMM's source
  code. The *setters* enables a user to change the pollutant
  concentration in a link or node at any time step.


### 3.1.4 qualrout.c

First, we modified `findStorageQual()` by adding
`Node[j].reactorQual[p] = c2` so that users can access the node reactor
concentration using the appropriate getter
([2](#tab:gett)).

Then, we modified `qualroutexecute()`. In `qualroutexecute()` we check
the value of the `extPollutFlag`. When `extPollutFlag` is set to 1, SWMM
does the following for nodes:

1.  runs `treatmntsetInflow` in treatmnt.c to compute the inflow
    concentrations to a node ([3.2.4](#treatment))

2.  runs `treatmnttreat()` in treatmnt.c to update the pollutant
    concentrations at a node after treatment
    ([3.2.4](#treatment))

3.  at the end of the time step, sets `extPollutFlag=0` so that if user
    does not want to have external control during the next time step,
    SWMM can reverts back to its traditional pollutant functionality

Finally, we modified `findLinkQual()`. Here is where the link
concentration is set when the *setter* is used
([3](#tab:sett)). We had to
use this function because treatmnt.c is only for updating node
concentrations. In `findLinkQual()`, we added `lossExtQual`, a new
double variable which is the loss value for external water quality. When
`extPollutFlag` is set to 1, SWMM does the following in
`findLinkQual()`:

1.  calculates `lossExtQual`

2.  inputs `lossExtQual` to the function `massbaladdReactedMass()`

3.  sets `Link[i].newQual[p] = Link[i].extQual[p]`

4.  resets the flag `Link[i].extPollutFlag[p] = 0` so that if user does
    not want to have external control during the next time step, SWMM
    can reverts back to its traditional pollutant functionality

### 3.1.5 treatmnt.c

First off, treatmnt.c is only for nodes since SWMM only allows pollutant
treatment in nodes. When
`Node[index].extPollutFlag[pollutantindex] = 1`, SWMM follows the
external pollutant handling functionality added to treatmnt.c. First,
SWMM runs `treatmntsetInflow()` which computes and saves array of inflow
concentrations to a node. Then, SWMM runs `treatmnttreat()`, doing the
following:

1.  Sets `R[p] = 0.0`, meaning it will compute removal using a treatment
    equation provided in the input file for that pollutant in that node

2.  Sets `cOut = Node[j].extQual[p]`

3.  Calculates mass loss (as it normally would)

4.  Resets the flag to default SWMM treatment
    `if (Node[j].extPollutFlag[p] == 1) Node[j].extPollutFlag[p] = 0`

5.  Adds mass balance totals and revises nodal concentration (as it
    normally would)

It should be noted that we do not set `newQual` from an external
function call directly, because we would have to re-implement mass
balance. By updating `cOut`, we can build on SWMM's existing mass
balance functionality. Furthermore, if we do not have the container
variable `extQual` ([1](#tab:variables)) and have to set these pollutants at each
step directly, we would have to interrupt the `treatmnttreat()` function
in qualrout.c, make an external function call to Python, read the
variable, set it, and repeat this for every node/link and pollutant. By
setting the pollutants in a container before the SWMM step is called, we
can limit the number of external function calls we have to make, thus
reducing the computational overhead.

## 4.0 Use Case

Users can access and modify pollutant concentrations in any node or link
during any routing time step. Users can use new *getters*
([2]) to access
pollutant-based variables to model pollutant transformations and then
set the new new pollutant concentration using new *setters* externally
(e.g., Python) ([3]).

Users can either (1) build their model directly in a Python script using
the appropriate *getters* and *setters*; or (2) add their new method to
*StormReactor*'s code base. [1](#fig:code) shows how a Python reactor model can be
implemented for a node. The code uses *getters* to obtain both water
quality and quantity variables which are then used to compute the new
nitrate concentration. Then the *setter* is used to set the new node
concentration in SWMM. [2](#fig:code2) shows how a Python erosion model can be
implemented for a link. The code uses *getters* to obtain both water
quality and quantity variables which are then used to compute the new
sediment concentration. Then the *setter* is used to set the new link
concentration in SWMM. Details on adding a new pollutant method to
*StormReactor*'s code base can be found
[here](https://github.com/kLabUM/StormReactor/blob/master/README.md).

![A Python code snippet that illustrates how to use the new *setter* for node water quality.](https://github.com/abhiramm7/Stormwater-Management-Model/blob/develop/docs/PollutantMods_UseCase.png)

**A Python code snippet that illustrates how to use the new *setter* for node water quality.**

![A Python code snippet that illustrates how to use the new *setter* for
link water quality.](https://github.com/abhiramm7/Stormwater-Management-Model/blob/develop/docs/PollutantMods_UseCase2.png)

**A Python code snippet that illustrates how to use the new *setter* for link water quality.**
