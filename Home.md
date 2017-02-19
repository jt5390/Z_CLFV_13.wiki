15/02/2017: Added Model File Z_MUE_UFO. This contains the SM Model File (SM.fr) with a Simple Extension (Z_mue_v1.fr) that adds a term couples Z-boson to electron and muon (via coupling gZmu).

[Make Sherpa read UFO model](page-generate-model)

       instruction on how to use docker and rivet with the basis analysis.
 1. For docker instructions and download https://rivet.hepforge.org/trac/wiki/Docker
 2. mkdir Analysis
 3. cd Analysis
 4. get rivet running in /Analysis: docker run -it --rm hepstore/rivet:2.5.3 bash
 5. download basis analysis: https://www.hepforge.org/downloads/rivet/MC_ZMUE.cc 
 6. download Ztautau background: https://www.hepforge.org/downloads/rivet/Ztautau_mue_100k.hepmc.gz
 7. compile Analysis: rivet-buildplugin RivetMyAnalyses.so MC_ZMUE.cc 
 8. list analysis: rivet --list-analyses --analysis-path=$PWD
 9. Run analysis: gunzip -c Ztautau_mue_100k.hepmc.gz | rivet -a MC_ZMUE --analysis-path=$PWD

                      instruction on running sherpa
* in Analysis folder: git init
* git clone https://github.com/jt5390/Z_CLFV_13
* cd Z_CLFV_13
* cd Ztautau_mue
* see run card: emacs Run.dat
* cd ..
* now to download sherpa docker: docker pull sherpamc/sherpa-basic:2.2.2
* enable parallel computing interface (n6 =6 threads):  alias mpiSherpa='docker run -it  --rm -u `id -u     $USER`  -v $PWD:$PWD -w    $PWD sherpamc/sherpa-       basic:2.2.2 mpirun -n 6 Sherpa'
* test sherpa with 1 event: mpiSherpa -f Run.dat -e 1
* Sherpa -f Run.dat EVENT_OUTPUT=HepMC_Short[Ztautau] -e 10k


                   instruction on applying analysis Z_MUE to sherpa BG
* cd Analysis
* rivet -a MC_ZMUE --pwd Z_CLFV_13/Ztautau_mue/Ztautau.hepmc 
* make plots in folder Z_tautau_BG_plots: rivet-cmphistos Rivet.yoda -o Z_tautau_BG_plots
* cd  Z_tautau_BG_plots
* make the plots from .dat files: make-plots *dat
* open MC_ZMUE_m_emu.pdf  and open MC_ZMUE_m_emu_truth.pdf



                    

