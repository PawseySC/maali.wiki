= Installation =

To get started you need to clone the maali git repository

    $ git clone https://github.com/Pawseyops/maali
    Cloning into 'maali'...
    remote: Counting objects: 308, done.
    remote: Compressing objects: 100% (6/6), done.
    remote: Total 308 (delta 2), reused 0 (delta 0), pack-reused 302
    Receiving objects: 100% (308/308), 72.53 KiB | 105 KiB/s, done.
    Resolving deltas: 100% (192/192), done.

You can then use the maali from github to install itself:

    $ ./maali -t maali -v 1.0b7
    Using ./maali.cyg for tool configuration information
    Warning: non-system build detected, overriding MAALI_TOOL_TYPE (currently tools) and setting to tool type to 'apps'
    downloading the source code for maali 1.0b7
    building maali 1.0b7 with binary
    .. check for build only modules
    .. unpacking the source code for maali 1.0b7
    .. compiling maali 1.0b7 with binary
    creating module in /group/director100/schibeci/software/sles11sp3/modulefiles/maali
    $ module use /group/director100/schibeci/software/sles11sp3/modulefiles
    $ module display maali
    -------------------------------------------------------------------
    /group/director100/schibeci/software/sles11sp3/modulefiles/maali/1.0b5:
    
    setenv		 MAALI_MAALI_HOME /group/director100/schibeci/software/sles11sp3/apps/binary/maali/1.0b5 
    setenv		 MAALI_DEFAULT_COMPILERS gcc/4.8.3 intel/15.0.3 
    setenv		 MAALI_DEFAULT_CUDA_COMPILERS cuda/6.0.37 
    setenv		 MAALI_DEFAULT_MPI mpt/2.12 
    setenv		 MAALI_DEFAULT_PYTHON python/2.6.8 python/2.6.9 python/2.7.5 python/2.7.6 
    setenv		 MAALI_DEFAULT_SYSTEM_GCC gcc/4.3.4 
    setenv		 MAALI_REQUIRED_SYSTEM_MODULES slurm/14.11.8 
    prepend-path	 PATH /group/director100/schibeci/software/sles11sp3/apps/binary/maali/1.0b5/bin 
    -------------------------------------------------------------------

By default maali has been configured to use the Pawsey environment variable <tt>MYGROUP</tt> to determine the install path:

    MAALI_ROOT="$MYGROUP/software/$MAALI_OS"
    MAALI_LOG_DIR="$HOME/.maali/$MAALI_OS/logs"
