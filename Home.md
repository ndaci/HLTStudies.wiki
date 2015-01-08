Install instructions

    # Install CMSSW
    scram p CMSSW_7_3_0
    cd CMSSW_7_3_0/src
    cmsenv
    
    # Install package
    mkdir HLTStudies
    cd HLTStudies
    eval "$(ssh-agent -s)";ssh-add ~/.ssh/id_rsa # define ssh agent
    git init
    git remote add origin git@github.com:ndaci/HLTStudies.git
    git fetch origin
    git pull origin master

    # Get your own branch if already existing
    git checkout --track origin/YourName
    
    # Create your own branch
    git checkout -b YourName
    git push origin YourName    
