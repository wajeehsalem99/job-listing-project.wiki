**Welcome to the job-listing-project wiki!**

job listing is a nodejs/expressjs application that connects to a sql database through mysql server 
make sure you download and install both nodejs and mysqlserver in your device 


# **project structure**
the projects uses a nodejs server whuch connects to SQl databases through my sql server 

## **database structure**
the database consists of 4 tables 
*  Employer 

`{`
  `name: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
  `email: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`

  `phone: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
`}`

*  Job (represents job posts by the Employer)

`{`
  `title: {`
    `type: DataTypes.STRING,`
  `},`
  `description: {`
    `type: DataTypes.STRING,`
  `},`
  `expiresAT: {`
    `type: DataTypes.DATE,`
  `},`
  `location: {`
    `type: DataTypes.STRING,`
  `},`
  `salary: {`
    `type: DataTypes.INTEGER,`
  `},`
  `requirements: {`
    `type: DataTypes.STRING,`
  `},`
  `profession: {`
    `type: DataTypes.STRING,`
  `},`
`}`

*  Application (represents the applications submitted for a specific job )

`{`
  `name: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
  `phone: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
  `email: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
`}`

*  Document (represent files submitted with application cv,coverletter,image)

` {`
  `type: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
  `asset_id: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
    `primaryKey: true,`
  `},`
  `public_id: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
  `format: {`
    `type: DataTypes.STRING,`
  `},`
  `url: {`
    `type: DataTypes.STRING,`
    `allowNull: false,`
  `},`
`}`


##  **Database Relations**

![Capture](https://github.com/wajeehsalem99/job-listing-project/assets/102970782/88368ae3-bd83-4615-9ff9-aa258f0f51b1)



#  **NodeJs Server**

##  *database configuration*

before starting the project you need to make sure you have the correct  credentials for your Mysql server connection in the `db.js` file 

for managing the database with nodejs we opted to use  **Sequelize** as ORM which  allows as : 
*  better management and control of the database tables 
*  more flexibility with working with java script objects than convention sql queries
 
##  **APIs**
the application provided  multiple functionalities through  APIs that are : 
*  view all job posts 
*  filter jobs through location , salary range , profession (speciality)
the filter are sent from the client through query string to allow bookmarking of these filter and saving them for the future 
the salary range filters is sent as an array were index 0 represents the minimum and index 1 represent the maximum 
*  search jobs : sent through string query  ,find jobs with key words (in the description , requirements , title , location etc..)
*  apply for a job 
*  view a specific job

###  **protected APIs** 
these are only accessible to the employer and  because this application lacks Authentication and authorisation methods the emplyerID will be sent with request query and will be verified by a middleware `verifyOwnership.js`
*  update a specific job
*  delete a specific job 
*  create a new job post 
*  view all application submitted to a specific job 

###  **External APIs** 
we used  **cloudinary** as a cloud storage for our application as it provides easy to use apis and better managment to the files stored the file is saved in the Database as a url referencing it to the cloudinary cloud 

###  **Dependencies**
*  express js
*  sequelize 
*  mysql
*  multer : parsing formdatas coming from the client 
*  datauri : converts buffer obtained from multer to a string to be uploaded through cloudinary API



