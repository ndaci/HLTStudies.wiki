Install instructions

    # Install CMSSW
    scram p CMSSW_7_4_0_pre9
    cd CMSSW_7_4_0_pre9/src
    cmsenv
    
    # Install package
    mkdir HLTStudies
    cd HLTStudies
    eval "$(ssh-agent -s)";ssh-add ~/.ssh/id_rsa # define ssh agent
    git init
    git remote add origin git@github.com:ndaci/HLTStudies.git
    git fetch origin

    # Get contents from the master branch
    git pull origin master
    # Alternatively you can directly track locally the remote master branch
    git checkout --track origin/master

    # Get your own branch if already existing
    git checkout --track origin/YourName
    
    # Create your own branch
    git checkout -b YourName
    git push origin YourName    

    # Compile the area before running any job
    scram b -j 4