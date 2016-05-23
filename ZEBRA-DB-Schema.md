
##**ZEBRA DB Schema**
![Image of DB schema](https://github.com/Limky/Graduation/blob/master/Documentations/image/ZEBRA%20DB.PNG)

## Query
CREATE SCHEMA `zebra` DEFAULT CHARACTER SET utf8 ;

CREATE TABLE `membertb` (
  `id` varchar(45) NOT NULL,
  `password` varchar(45) NOT NULL,
  `name` varchar(45) NOT NULL,
  `phoneNumber` varchar(45) NOT NULL,
  `point` bigint(20) NOT NULL,
  `level` int(11) NOT NULL,
  `memberUrl` varchar(45) NOT NULL,
  `lastReviewDate` date NOT NULL,
  `reviewCount` int(11) NOT NULL,
  `totalReviewCount` int(11) NOT NULL,
  PRIMARY KEY (`id`)
) 

CREATE TABLE `enterprisetb` (
  `companyName` varchar(45) NOT NULL,
  `email` varchar(45) NOT NULL,
  `password` varchar(45) NOT NULL,
  PRIMARY KEY (`companyName`)
) 

CREATE TABLE `producttb` (
  `barcode` varchar(45) NOT NULL,
  `productName` varchar(45) NOT NULL,
  `description` longtext NOT NULL,
  `starPoint` double NOT NULL,
  `category` varchar(45) NOT NULL,
  `productUrl` longtext NOT NULL,
  `scanCount` int(11) NOT NULL,
  `companyName` varchar(45) NOT NULL,
  `totalReviewCount` int(11) NOT NULL,
  PRIMARY KEY (`barcode`)
) 


CREATE TABLE `reviewtb` (
  `index` int(11) NOT NULL AUTO_INCREMENT,
  `id` varchar(45) NOT NULL,
  `barcode` varchar(45) NOT NULL,
  `reviewText` longtext NOT NULL,
  `starPoint` double NOT NULL,
  `memberUrl` varchar(45) NOT NULL,
  PRIMARY KEY (`index`)
) 


CREATE TABLE `applytb` (
  `index` int(11) NOT NULL AUTO_INCREMENT,
  `barcode` varchar(45) NOT NULL,
  `id` varchar(45) NOT NULL,
  `productName` varchar(45) NOT NULL,
  PRIMARY KEY (`index`)
)

