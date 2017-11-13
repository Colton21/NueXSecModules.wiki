Particle Container Objects are stored in the TPC Object Container Class as these are the reconstructed Pandora PFParticles which are associated with the candidate neutrino objects, whose hierarchy I use to also create the TPC Object containers.

As with the TPC Object, all of the functions here have both their shown version ("Getter") and a "Setter" version. Simply append "Set" to the beginning of any of the functions.

```c++
int Index() const; //index is particle number in tpc object container

std::string Origin() const; //this is the particle origin

int MCPdgCode           () const;//true pdg code for the pfp - this is 0 if the particle is unmatched
int MCNuPdgCode         () const;//true nu pdg code (parent) for the pfp
int MCParentPdg         () const;//true parent pdg of the pfp - 0 if unmatched
bool IsNeutrino         () const;//is the pfparticle 12 / 14 pdg code
bool IsPrimary          () const;//not set
int PFParticlePdgCode   () const;//Pandora reconstructed pdg code
int PFParticleNuPdgCode () const;//Also not set - use instead PFParticleParentPdgCode
//const int PFParticleNuIndex();
int PFParticleParentPdgCode() const;//Returns Pandora parent particle pdg code - typically 12/14
//Interaction mode is only valid for true neutrino interactions which were also truth matched
//0 QE, 1 RES, 2 DIS, 3 COH, 10 MEC
int Mode () const;
int CCNC () const;//0 is cc, 1 is nc

//vertex for both mc and pfp - pfp vertex should always be filled
//mc vertex has default value -999 and is used for unmatched particles
//Corsika generated cosmic rays will use a true vertex at point of generation
//to get a true vertex where the particle interacts, need to use MCTrack
//in current files, no MCTruth/MCParticle -> MCTrack association.
double mcVtxX () const;
double mcVtxY () const;
double mcVtxZ () const;
double pfpVtxX() const;
double pfpVtxY() const;
double pfpVtxZ() const;

//Both mcDir and pfpDir have been converted into the directional unit vector components (0->1).
double mcDirX   () const;
double mcDirY   () const;
double mcDirZ   () const;
double pfpDirX  () const;
double pfpDirY  () const;
double pfpDirZ  () const;

//mc theta and phi use the mc directions and are therefore 0 otherwise.
double mcTheta  () const;
double mcPhi    () const;
double pfpTheta () const;
double pfpPhi   () const;

//length is calculated uniquely for either recob::Track and recob::Shower, cm
double mcLength   () const;
double pfpLength  () const;

//energy is calculated uniquely for recob::Track and recob::Shower, GeV
//track energy is not properly filled in the recob::Track variables. Default seems to be 1
//mcNeutrinoEnergy only valid for true neutrino interactions, otherwise 0
double mcEnergy         () const;
double mcMomentum       () const;
double pfpMomentum      () const;
double mcNeutrinoEnergy () const;

//Not yet filled
double Completeness () const;
double Purity       () const;

//MC hits are filled - but based purely on those matched to the pfp hits
int NumMCHits   () const;
int NumMCHitsU  () const;
int NumMCHitsV  () const;
int NumMCHitsW  () const;
int NumPFPHits  () const;
int NumPFPHitsU () const;
int NumPFPHitsV () const;
int NumPFPHitsW () const;

//not filled
int NumMatchedHits  () const;
int NumMatchedHitsU () const;
int NumMatchedHitsV () const;
int NumMatchedHitsW () const;

//mc open angle is not filled
//actually what true variable to use... something in MCShower?
double mcOpenAngle  () const;
double pfpOpenAngle () const;

//dQdx is defined per cluster per wire plane (though we should always expect only 1 cluster per plane)
//dEdx is defined simply per wire plane, having taken the sum of the clusters per plane
//the dQdx and dEdx methods are taken from techniques used by the ArgoNeuT experiment.
//This is only valid for shower pfparticles in this code.
std::vector< std::vector< double > > PfpClusterdQdx () const;
std::vector< double > PfpdEdx () const;
```