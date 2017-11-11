Particle Container Objects are stored in the TPC Object Container Class as these are the reconstructed Pandora PFParticles which are associated with the candidate neutrino objects, whose hierarchy I use to also create the TPC Object containers.

As with the TPC Object, all of the functions here have both their shown version ("Getter") and a "Setter" version. Simply append "Set" to the beginning of any of the functions.

```c++
int Index() const; //index is particle number in tpc object container

std::string Origin() const; //this is the particle origin

int MCPdgCode           () const;//true pdg code for the pfp
int MCNuPdgCode         () const;//true nu pdg code (parent) for the pfp
int MCParentPdg         () const;//true parent pdg of the pfp
bool IsNeutrino         () const;//is the pfparticle 12 / 14 pdg code
bool IsPrimary          () const;
int PFParticlePdgCode   () const;
int PFParticleNuPdgCode () const;
//const int PFParticleNuIndex();
int PFParticleParentPdgCode() const;
int Mode () const;
int CCNC () const;//0 is cc, 1 is nc

double mcVtxX () const;
double mcVtxY () const;
double mcVtxZ () const;
double pfpVtxX() const;
double pfpVtxY() const;
double pfpVtxZ() const;

double mcDirX   () const;
double mcDirY   () const;
double mcDirZ   () const;
double pfpDirX  () const;
double pfpDirY  () const;
double pfpDirZ  () const;

double mcTheta  () const;
double mcPhi    () const;
double pfpTheta () const;
double pfpPhi   () const;

double mcLength   () const;
double pfpLength  () const;

double mcEnergy         () const;
double mcMomentum       () const;
double pfpMomentum      () const;
double mcNeutrinoEnergy () const;

double Completeness () const;
double Purity       () const;

int NumMCHits   () const;
int NumMCHitsU  () const;
int NumMCHitsV  () const;
int NumMCHitsW  () const;
int NumPFPHits  () const;
int NumPFPHitsU () const;
int NumPFPHitsV () const;
int NumPFPHitsW () const;

int NumMatchedHits  () const;
int NumMatchedHitsU () const;
int NumMatchedHitsV () const;
int NumMatchedHitsW () const;

double mcOpenAngle  () const;
double pfpOpenAngle () const;

std::vector< std::vector< double > > PfpClusterdQdx () const;
std::vector< double > PfpdEdx () const;
```