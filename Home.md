# Scripts

## TemplateFill.pl 
The TemplafeFill.pl script is used during deployments but can also be used to quickly configure a code base for a developers sandbox.  This script will search for all templated configuration files and replace values based on the given data file. Values in the datafile are a basic key=value pair with no complex structures.   However, you can Namespace your variables as needed.  The default variable in the template is specified by `[% VARNAME %]`.  Also, the TemplateFill.pl script  


	Usage: ./templateFill.pl -help | -usage
               ./templateFill.pl -data <file> [-dir <directory>] [-debug] [-verbose]
        
        autoescape <opt>   - Set AutoEscape (off|false) default <on>
        data <file>        - Set the datafile to <file> (or set ENV TEMPLATE_DATA)
        debug              - Turn DEBUG on
        dir <directory>    - Start looking for the template in this <dir> (default ./)
        failonwarn         - Exit a nonzero if there are any warnings during processing
        help               - Display this usage
        verbose            - Turn VERBOSE mode. 


### Installation
You will need to pull the script from the github repo (build-utils)
#### Linux Ubuntu/Debian:
On you local system you will need to install a perl module
 
    #       sudo apt-get install libfile-find-rule-perl

#### Mac/OSx
To install the needed Perl Module, you can use CPAN. From a Terminal Window (tested with macports/port)

    sudo -s
    su - root
    perl -MCPAN -e shell
    install File::Find::Rule
    exit
 

### DataFile
Data files should be in Key=Value per single line.   Comments are allowed and are prefixed with a `#` (pound/number sign).  Variables can be defined in the datafile and also referenced in the same data file.  To reference a variable in the data file you specify the variable `${var}`.   
`export TEMPLATE_DATA=~/mysandbox.data`
    
Example DataFile (`~/mysandbox.data`): 

    # Set the working environment
    env=dev
    Host=someserver.${env}.somedomain.com
    db_host=dbserver.${env}.somedomain.com
    db_user=someuser
    db_port=5432
    db_pass=goodpasshere#

#### Data File syntax

    key=value
    key='value'
    key="value" 


### Template File

To create a file to be used as a template you must add a suffix (currently `.tt2`) to the end of the filename. 
Example `config.ini.tt2`

    # This is my new service configuration file
    TARGETDBHOST=[% db_host %]
    TARGETDBPORT=[% db_port %]
    ... 


##### Variable Subactions

###### noescape

The noescape subaction allows you to turn off the escape functionality for a single variable replacement.  For example if your data.dat file contains

    mykey=["somevalue","anothervalue"]

And your template.json.tt2 file contains the noescape subaction and you have autoescape on (which is on by default)  

    SOMEVALUE=[% noescape:mykey %]
    STANDARDVALUE=[% mykey %]

The output would be (and this example is using .json replacement mapping)

    SOMEVALUE=["somevalue","anothervalue"]
    STANDARDVALUE=[\"somevalue\",\"anothervalue\"]


##### Automatic Character Escaping
Template files that end is specific suffixes (example: `myConfig.js.tt2`) will have specific characters escaped based on the current escape map:

        'json'=> {'\\'=>'\\\\','"'=>'\"' },
        'js'=> {'\\'=>'\\\\','"'=>'\"',"'"=>"\\'" },
        'properties'=> {'\\'=>'\\\\','"'=>'\"' },
        'xml'=> {"'"=>'&apos;','"'=>'&quot;','&'=>'&amp;','<'=>'&lt;','>'=>'&gt;' },
        'html'=> {"'"=>'&apos;','"'=>'&quot;','&'=>'&amp;','<'=>'&lt;','>'=>'&gt;' },
        'csv'=> {'"'=>'""'},
        'sql'=> {"'"=>"''"},
        'ini'=> {'\\'=>'\\\\',';'=>'\\;','#'=>'\\#','='=>'\\=',':'=>'\\:' },

##### Manual Character Escaping
The template can contain a replacement specification that can be used to provide custom escaping or to override auto-escaping.  This format is `[% escape:CHAR=REPLACEMENT %]`

    [% escape:'=mysinglequote %] 

##### FileCopy
The template can specify a template be completely replaced with a single file. To do this, only one line must exist in the file and it must be a valid filecopy formatted line:  `[% filecopy:KEY %] 

    [% filecopy:envimage.png %]

Where the key is located in the data source and it points to a valid file.  Note the path is relative to the location of the data file itself.

    ...
    envimage.png=/files/someimage.png
    ...


    

### Tips
##### bash aliases
You can create multiple shell aliases to this script for different codebase paths. 
For example in your `~/.bashrc` or `~/.profile` you can do the following:  (assuming you created your template data in your home directory and called the file `mysandbox.data`, and you checked out the build_utils git repo in your `~/code` directory)

    export TEMPLATE_DATA=~/mysandbox.data
    alias tfill='~/code/build-utils/templateFill.pl -verbose'
    alias tfill_fb='~/code/build-utils/templateFill.pl -verbose -dir ~/code/form-builder/'
    alias tfill_bx='~/code/build-utils/templateFill.pl -verbose -dir ~/code/bx/'
    alias tfill_f='~/code/build-utils/templateFill.pl -verbose -dir ~/code/fullfillment/'

Then you can simply run `tfill_fb` to autopopulate any configuration files that are properly configured. 

##### output warnings
If variables are configured in the template but not defined in the data source file, the value will be set to `MISSING` and it will output a message to the screen when you run the command.  Watch for these warnings and append your data source file accordingly if you want the application/service to run as configured. 
The warning message should tell you which file (minus the template suffix `.tt2` contains the variable) and what the variable name is.  Here are some examples of `Missing value Warnings`

    [Mon Mar  2 15:24:35 2015] [11116] [warn] (t/testdata/dir1/subdir2/test.suff:9) Missing value in config: 'somemissing.value' 
    [Mon Mar  2 15:24:35 2015] [11116] [warn] (t/testdata/dir2/appConfig.ini:4) Missing value in config: 'password' 
    [Mon Mar  2 15:24:35 2015] [11116] [warn] (t/testdata/dir2/appConfig.ini:6) Missing value in config: 'blahbllaahh' 
    [Mon Mar  2 15:24:35 2015] [11116] [warn] (t/testdata/file_suffix/config.json:5) Missing value in config: 'data.json' 




