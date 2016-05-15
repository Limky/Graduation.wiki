
##**ZEBRA DB Schema**
![Image of DB schema](https://github.com/Limky/Graduation/blob/master/Documentations/image/ZEBRA%20DB.PNG)

## Query

CREATE SCHEMA IF NOT EXISTS `test` DEFAULT CHARACTER SET utf8 ;
USE `test` ;

CREATE TABLE IF NOT EXISTS `test`.`Review` (
  `index` INT NOT NULL AUTO_INCREMENT,
  `id` VARCHAR(45) NOT NULL,
  `barcode` INT NOT NULL,
  `rv_text` LONGTEXT NOT NULL,
  PRIMARY KEY (`index`))
ENGINE = InnoDB;

CREATE TABLE IF NOT EXISTS `test`.`Member` (
  `id` VARCHAR(45) NOT NULL,
  `password` VARCHAR(45) NOT NULL,
  `point` BIGINT(0) NOT NULL,
  `level` INT NOT NULL,
  `member_url` VARCHAR(45) NULL,
  PRIMARY KEY (`id`))
ENGINE = InnoDB;

CREATE TABLE IF NOT EXISTS `test`.`Product` (
  `barcode` BIGINT(0) NOT NULL,
  `pd_name` VARCHAR(45) NULL,
  `starpoint` INT NULL,
  `category` VARCHAR(45) NULL,
  `description` LONGTEXT NULL,
  `product_url` VARCHAR(45) NULL,
  `scan_count` INT NULL,
  PRIMARY KEY (`barcode`))
ENGINE = InnoDB;
