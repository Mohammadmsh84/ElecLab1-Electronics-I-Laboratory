# Electronics I Laboratory

**Repository owner:** Mohammad Mahdi Shamsaei  
**Student ID:** 402101996

This repository organizes prelaboratory work for experiments 2 through 7. It contains LTspice circuits and images extracted from the supplied simulation and calculation reports. The PDF and Word reports themselves are intentionally excluded.

## Experiments

| Folder | Main subject | Included evidence |
| --- | --- | --- |
| `prelabs/PreLab02` | Diode and rectification behavior | Four extracted simulation figures; no editable schematic was supplied |
| `prelabs/PreLab03` | LM741 comparator, peak detector, and AC response | Three `.asc` circuits and transient/frequency-response images |
| `prelabs/PreLab04` | Three-op-amp instrumentation amplifier | OP07 schematic, netlist, simulation log/raw files, and extracted circuit/waveform images |
| `prelabs/PreLab05` | Common-emitter BJT amplification and distortion | Editable 2N3904 circuit, hand calculations, waveforms, FFT, and THD illustration |
| `prelabs/PreLab06` | Emitter follower and load sweep | 2N3904 circuit, bias calculations, transient/AC plots, and stepped-load results |
| `prelabs/PreLab07` | Multistage BJT amplifier | Schematic, operating-point tables, and transient measurements |

## Running the circuits

Install LTspice, clone the repository, and open the `.asc` file for the chosen prelab. Keep the companion files in their experiment folder. Select **Run**, then probe the circuit nodes or open the saved waveform data where available. The analysis directives in each schematic determine whether a transient, AC, or parameter-sweep analysis runs.

The LM741 and OP07 circuits require the corresponding symbols and device models in the local LTspice installation. The archive did not include separate custom model libraries. If a symbol is unavailable, install the matching model rather than silently substituting a different op amp. The images document the original supplied runs; native LTspice execution was not performed during publication preparation.

## Reading the evidence

Each prelab README explains its circuit and lists the actual files. Its figure gallery contains all extracted embedded simulation or calculation images, indexed by source page and extraction order. Operating-point screenshots, AC plots, FFT plots, and time-domain traces are preserved as evidence of different analysis steps. Image order does not imply a fresh simulation run.

The instrumentation-amplifier structure follows a differential-gain relationship of the form

$$A_d=\left(1+\frac{2R}{R_G}\right)\frac{R_f}{R_{in}},$$

with the actual resistor values retained in the schematic. Distortion is examined using the supplied harmonic/FFT evidence and the standard relationship

$$THD=\frac{\sqrt{V_2^2+V_3^2+\cdots}}{V_1}\times100\%.$$

The extracted figures were checked for readability and identity fields. Report prose, cover pages, and report files are not included.

## Visual overview

![Electronics I Laboratory project evidence](prelabs/PreLab07/figures/page-02-figure-01.png)

## Browse the collection

- [prelabs](prelabs/README.md)

Every directory has an English index and relevant image links. Figure directories provide complete inline galleries. Existing source reports retain their original technical language; the added repository documentation is English.

See [publication notes](PUBLICATION_NOTES.md) for source handling and validation.
