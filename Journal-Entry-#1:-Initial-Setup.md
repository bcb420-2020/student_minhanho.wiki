## Table of Contents
* [Initial Set-Up](#setup)
    * [Objective](#objective)
    * [Progress](#progress)
    * [Conclusion and Outlook](#conclusion)

## Initial Set-Up
Time estimated: 2h - Time taken: 6h - Date started: 2020-01-09 - Date completed: 2020-01-09

_(Time taken doesn't account for breaks between)_

### Objective
* Setup my Student Wiki
* Finish my first journal (doing this as we speak)
* Download and install Docker
    * Tinker with Docker
    * Create a new image and container from the [BCB420 Dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile)

### Progress
* Created my Github wiki main page in my designated BCB420 repository
    * Added the basic information based on the [Example Student wiki](https://github.com/bcb420-2020/ExampleStudent/wiki)
        * Looked at a few other students' wiki pages to get a feel of using Github wiki format
        * This is not the exact same as MediaWiki (like in BCH441) but not too time consuming to set up
    * Added my Github wiki and repository link to the Student page [here](https://github.com/bcb420-2020/Student_Wiki/wiki)
* Went to the [Docker webpage](https://hub.docker.com/)
    * Created user
    * Downloaded Docker for Desktop
* Created a BCB420 directory in my own local machine
* Git cloned [BCB420 General Course Info repository](https://github.com/bcb420-2020/General_Course_Info) to have a local copy of the [Dockerfile](https://github.com/bcb420-2020/General_Course_Info/blob/master/Dockerfile) in the created directory
    * Navigated into local repo directory
    * Read over [this](https://codefresh.io/docker-tutorial/build-docker-image-dockerfiles/) tutorial/webpage, then:
    * Created Docker image of Dockerfile using `docker build ./`
        * This returned `The command '/bin/sh -c install2.r     -d TRUE -e     -r "https://cran.rstudio.com"     -r "http://www.bioconductor.org/packages/release/bioc"     TCGAbiolinks     RTCGAToolbox' returned a non-zero code: 1`, unsure why
        * But this did create a Docker image (?)
    * Read this documentation https://docs.docker.com/engine/reference/commandline/create/, then:
    * Created Docker container of Dockerfile using `docker create --name myConTest -p 87:87 bioconductor/release_core2:R3.6.0_Bioc3.9`

### Conclusion and Outlook
* Learned to work with Docker
    * I need to read and work with further examples to really see the functionality and advantages of Docker (though this is likely a course requirement?)
    * Though I created a Docker image and container I don't know exactly how to use Docker
* First journal entry completed
* **Up Next:** Reviewing Basic course prep, R basics and Bioinformatics basics for the mock quiz