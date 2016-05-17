
##**ZEBRA DB Schema**
![Image of DB schema](https://github.com/Limky/Graduation/blob/master/Documentations/image/ZEBRA%20DB.PNG)

## Query
CREATE SCHEMA `zebra` DEFAULT CHARACTER SET utf8 ;

CREATE TABLE `zebra`.`member` (  
  `id` VARCHAR(45) NOT NULL,  
  `password` VARCHAR(45) NOT NULL,  
  `name` VARCHAR(45) NOT NULL,  
  `phoneNumber` INT NOT NULL,  
  `point` BIGINT(0) NOT NULL,  
  `level` INT NOT NULL,  
  `memberUrl` VARCHAR(45) NOT NULL,  
  `lastReviewDate` DATE NOT NULL,  
  `reviewCount` INT NOT NULL,  
  `totalReviewCount` INT NOT NULL,  
  PRIMARY KEY (`id`))  

CREATE TABLE `zebra`.`Enterprise` (  
  `companyName` VARCHAR(45) NOT NULL,  
  `email` VARCHAR(45) NOT NULL,  
  `password` VARCHAR(45) NOT NULL,  
  PRIMARY KEY (`companyName`))  

CREATE TABLE `zebra`.`product` (  
  `barcode` BIGINT(0) NOT NULL,  
  `productName` VARCHAR(45) NOT NULL,  
  `description` LONGTEXT NOT NULL,  
  `starpoint` INT NOT NULL,  
  `category` VARCHAR(45) NOT NULL,  
  `productUrl` VARCHAR(45) NOT NULL,  
  `scanCount` INT NOT NULL,  
  `companyName` VARCHAR(45) NOT NULL,  
  `totalReviewCount` INT NOT NULL,  
  `productcol` VARCHAR(45) NOT NULL,  
  PRIMARY KEY (`barcode`))  

CREATE TABLE IF `zebra`.`review` (  
  `index` INT NOT NULL AUTO_INCREMENT,  
  `id` VARCHAR(45) NOT NULL,  
  `barcode` INT NOT NULL,  
  `reviewText` LONGTEXT NOT NULL,  
  `starPoint` INT NOT NULL,  
  PRIMARY KEY (`index`))  

