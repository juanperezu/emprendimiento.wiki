Colocar el scripT generado por el motor de bases de datos
-- phpMyAdmin SQL Dump
-- version 5.2.1
-- https://www.phpmyadmin.net/
--
-- Servidor: bwoy1hycvzysaewraqlz-mysql.services.clever-cloud.com:3306
-- Tiempo de generación: 07-11-2023 a las 15:09:10
-- Versión del servidor: 8.0.15-5
-- Versión de PHP: 8.2.11

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Base de datos: `bwoy1hycvzysaewraqlz`
--

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tblanotacion`
--

CREATE TABLE `tblanotacion` (
  `cons` int(11) NOT NULL,
  `documento` int(11) NOT NULL,
  `cons_partido` int(11) NOT NULL,
  `fecha` varchar(10) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tblanotacion`
--

INSERT INTO `tblanotacion` (`cons`, `documento`, `cons_partido`, `fecha`) VALUES
(1, 73, 5, '25-08-2023'),
(2, 74, 5, '25-08-2023'),
(3, 65, 5, '25-08-2023'),
(4, 67, 5, '25-08-2023'),
(5, 72, 5, '25-08-2023');

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tblequipo`
--

CREATE TABLE `tblequipo` (
  `cons` int(2) NOT NULL,
  `nombre` varchar(30) NOT NULL,
  `categoria` char(2) NOT NULL,
  `grupo` char(4) NOT NULL,
  `estado` varchar(15) NOT NULL DEFAULT 'Activo',
  `capitan` varchar(40) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tblequipo`
--

INSERT INTO `tblequipo` (`cons`, `nombre`, `categoria`, `grupo`, `estado`, `capitan`) VALUES
(1, 'Chigorodó', '03', '10.0', 'Activo', 'Felipe Quiros Baena'),
(2, 'Postobon', '03', '11.0', 'Activo', 'Esteban Cardona'),
(3, '200 de cilantro', '03', '06.2', 'Activo', 'Walter Payares'),
(4, 'Vallardygans', '03', '10.0', 'Activo', 'Alexander Vélez'),
(5, 'Nacional', '03', '9.1', 'Activo', 'Pedro Castillo'),
(6, 'Medellín', '03', '9.2', 'Activo', 'Leonel Alvarez'),
(7, 'Aguilas Doradas', '03', '8.1', 'Activo', 'Alexis Mendoza'),
(8, 'Millonarios', '03', '8.2', 'Activo', 'Capitan grupo 8.2'),
(9, 'Pasto', '03', '7.1', 'Activo', 'Luis F. Súarez'),
(10, 'America', '03', '7.2', 'Activo', 'Edwin Cardona'),
(11, 'Junior', '03', '6.1', 'Activo', 'Quintero'),
(12, 'Envigado', '03', '6.2', 'Activo', 'Felipe Jaramillo'),
(13, 'Cali', '03', '6.3', 'Activo', 'Teofilo Gutierrez');

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tblfaltas`
--

CREATE TABLE `tblfaltas` (
  `cons` int(11) NOT NULL,
  `documento` int(11) NOT NULL,
  `cons_partido` int(4) NOT NULL,
  `fecha` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `falta` varchar(10) NOT NULL,
  `cons_juez` int(3) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tblfaltas`
--

INSERT INTO `tblfaltas` (`cons`, `documento`, `cons_partido`, `fecha`, `falta`, `cons_juez`) VALUES
(1, 65, 5, '2023-08-28 08:44:31', 'Amarilla', 1),
(2, 66, 5, '2023-08-28 08:49:35', 'Amarilla', 1),
(3, 80, 5, '2023-08-28 08:49:35', 'Roja', 1),
(4, 79, 5, '2023-08-28 08:49:35', 'Amarilla', 1),
(5, 67, 5, '2023-08-28 08:49:35', 'Azul', 1),
(6, 68, 5, '2023-08-28 08:52:41', 'Amarilla', 1),
(7, 79, 5, '2023-08-28 08:52:41', 'Azul', 1),
(8, 78, 5, '2023-08-28 08:52:41', 'Amarilla', 1),
(9, 70, 5, '2023-08-28 08:52:41', 'Azul', 1);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tbljuez`
--

CREATE TABLE `tbljuez` (
  `cons` int(2) NOT NULL,
  `nombre` varchar(30) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tbljuez`
--

INSERT INTO `tbljuez` (`cons`, `nombre`) VALUES
(1, 'JH'),
(2, 'Querubin'),
(3, 'Pino');

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tbljugador`
--

CREATE TABLE `tbljugador` (
  `documento` int(4) NOT NULL,
  `nombres` varchar(30) NOT NULL,
  `apellidos` varchar(30) NOT NULL,
  `genero` char(1) NOT NULL,
  `codigo_equipo` int(2) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tbljugador`
--

INSERT INTO `tbljugador` (`documento`, `nombres`, `apellidos`, `genero`, `codigo_equipo`) VALUES
(1, 'Juan Felipe', 'Quiros Baena', 'M', 1),
(2, 'A', 'Apellido A', 'M', 1),
(3, 'B', 'Apellido B', 'M', 1),
(4, 'C', 'Apellido c', 'M', 1),
(5, 'd', 'Apellido d', 'M', 1),
(6, 'e', 'Apellido e', 'M', 1),
(7, 'f', 'Apellido f', 'M', 1),
(8, 'g', 'Apellido g', 'M', 1),
(9, 'B', 'Apellido B', 'M', 2),
(10, 'C', 'Apellido c', 'M', 2),
(11, 'd', 'Apellido d', 'M', 2),
(12, 'e', 'Apellido e', 'M', 2),
(13, 'f', 'Apellido f', 'M', 2),
(14, 'g', 'Apellido g', 'M', 2),
(15, 'g', 'Apellido g', 'M', 2),
(16, 'g', 'Apellido g', 'M', 2),
(19, 'g', 'Apellido g', 'M', 3),
(20, 'g', 'Apellido g', 'M', 3),
(21, 'g', 'Apellido g', 'M', 3),
(22, 'g', 'Apellido g', 'M', 3),
(23, 'g', 'Apellido g', 'M', 3),
(24, 'g', 'Apellido g', 'M', 3),
(25, 'NombA', 'Apellidos A', 'M', 4),
(26, 'NombB', 'Apellidos B', 'M', 4),
(27, 'NombC', 'Apellidos C', 'M', 4),
(28, 'NombD', 'Apellidos D', 'M', 4),
(29, 'NombE', 'Apellidos E', 'M', 4),
(30, 'NombF', 'Apellidos F', 'M', 4),
(31, 'NombG', 'Apellidos G', 'M', 4),
(32, 'NombH', 'Apellidos H', 'M', 4),
(33, 'nombre', 'apellid', 'M', 5),
(34, 'nombre', 'apellid', 'M', 5),
(35, 'nombre', 'apellid', 'M', 5),
(36, 'nombre', 'apellid', 'M', 5),
(37, 'nombre', 'apellid', 'M', 5),
(38, 'nombre', 'apellid', 'M', 5),
(39, 'nombre', 'apellid', 'M', 5),
(40, 'nombre', 'apellid', 'M', 5),
(41, 'nombre', 'apellid', 'M', 6),
(42, 'nombre', 'apellid', 'M', 6),
(43, 'nombre', 'apellid', 'M', 6),
(44, 'nombre', 'apellid', 'M', 6),
(45, 'nombre', 'apellid', 'M', 6),
(46, 'nombre', 'apellid', 'M', 6),
(47, 'nombre', 'apellid', 'M', 6),
(48, 'nombre', 'apellid', 'M', 6),
(49, 'nombre', 'apellid', 'M', 7),
(50, 'nombre', 'apellid', 'M', 7),
(51, 'nombre', 'apellid', 'M', 7),
(52, 'nombre', 'apellid', 'M', 7),
(53, 'nombre', 'apellid', 'M', 7),
(54, 'nombre', 'apellid', 'M', 7),
(55, 'nombre', 'apellid', 'M', 7),
(56, 'nombre', 'apellid', 'M', 7),
(57, 'nombre', 'apellid', 'M', 8),
(58, 'nombre', 'apellid', 'M', 8),
(59, 'nombre', 'apellid', 'M', 8),
(60, 'nombre', 'apellid', 'M', 8),
(61, 'nombre', 'apellid', 'M', 8),
(62, 'nombre', 'apellid', 'M', 8),
(63, 'nombre', 'apellid', 'M', 8),
(64, 'nombre', 'apellid', 'M', 8),
(65, 'Felipe', 'Quiroz', 'M', 9),
(66, 'Pedro', 'Salinas', 'M', 9),
(67, 'Leonel', 'Alvarez', 'M', 9),
(68, 'René', 'Higuita', 'M', 9),
(69, 'nombre', 'apellid', 'M', 9),
(70, 'Juan David', 'Alvarez', 'M', 9),
(71, 'nombre', 'apellid', 'M', 9),
(72, 'nombre', 'apellid', 'M', 9),
(73, 'nombre', 'apellid', 'M', 10),
(74, 'nombre', 'apellid', 'M', 10),
(75, 'nombre', 'apellid', 'M', 10),
(76, 'nombre', 'apellid', 'M', 10),
(77, 'nombre', 'apellid', 'M', 10),
(78, 'Cesar', 'Cueto', 'M', 10),
(79, 'Eduardo', 'Pimentel', 'M', 10),
(80, 'Joaquin', 'Arritoquieto', 'M', 10),
(81, 'nombre', 'apellid', 'M', 11),
(82, 'nombre', 'apellid', 'M', 11),
(83, 'nombre', 'apellid', 'M', 11),
(84, 'nombre', 'apellid', 'M', 11),
(85, 'nombre', 'apellid', 'M', 11),
(86, 'nombre', 'apellid', 'M', 11),
(87, 'nombre', 'apellid', 'M', 11),
(88, 'nombre', 'apellid', 'M', 11),
(89, 'nombre', 'apellid', 'M', 12),
(90, 'nombre', 'apellid', 'M', 12),
(91, 'nombre', 'apellid', 'M', 12),
(92, 'nombre', 'apellid', 'M', 12),
(93, 'nombre', 'apellid', 'M', 12),
(94, 'nombre', 'apellid', 'M', 12),
(95, 'nombre', 'apellid', 'M', 12),
(96, 'nombre', 'apellid', 'M', 12),
(97, 'nombre', 'apellid', 'M', 13),
(98, 'nombre', 'apellid', 'M', 13),
(99, 'nombre', 'apellid', 'M', 13),
(100, 'nombre', 'apellid', 'M', 13),
(101, 'nombre', 'apellid', 'M', 13),
(102, 'nombre', 'apellid', 'M', 13),
(103, 'nombre', 'apellid', 'M', 13),
(104, 'nombre', 'apellid', 'M', 13);

-- --------------------------------------------------------

--
-- Estructura de tabla para la tabla `tblpartido`
--

CREATE TABLE `tblpartido` (
  `cons` int(11) NOT NULL,
  `cons_equipo1` int(3) NOT NULL,
  `cons_equipo2` int(3) NOT NULL,
  `fecha` varchar(10) NOT NULL,
  `anotacion_equipo1` int(2) NOT NULL,
  `anotacion_equipo2` int(2) NOT NULL,
  `cod_juez` int(2) NOT NULL,
  `hora` varchar(10) NOT NULL,
  `estado` char(2) NOT NULL DEFAULT '0'
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Volcado de datos para la tabla `tblpartido`
--

INSERT INTO `tblpartido` (`cons`, `cons_equipo1`, `cons_equipo2`, `fecha`, `anotacion_equipo1`, `anotacion_equipo2`, `cod_juez`, `hora`, `estado`) VALUES
(1, 1, 2, '21-08-2023', 0, 0, 3, '02:05:00', '0'),
(2, 3, 4, '22-08-2023', 0, 0, 1, '02:05:00', '0'),
(3, 5, 6, '23-08-2023', 0, 0, 1, '02:05:00', '0'),
(4, 7, 8, '24-08-2023', 0, 0, 1, '02:05:00', '0'),
(5, 9, 10, '28-08-2023', 0, 0, 1, '08:50:00', '0'),
(6, 11, 12, '28-08-2023', 0, 0, 1, '02:05:00', '0'),
(7, 13, 1, '29-08-2023', 0, 0, 1, '02:05:00', '0'),
(8, 12, 2, '30-08-2023', 0, 0, 1, '02:05:00', '0'),
(9, 11, 3, '31-08-2023', 0, 0, 1, '02:05:00', '0'),
(10, 10, 4, '01-09-2023', 0, 0, 1, '02:05:00', '0'),
(11, 9, 5, '02-09-2023', 0, 0, 1, '02:05:00', '0'),
(12, 8, 6, '03-09-2023', 0, 0, 1, '02:05:00', '0'),
(13, 8, 9, '23-08-2023', 0, 0, 2, '02:05:00', '0'),
(14, 5, 4, '24-08-2023', 0, 0, 2, '02:05:00', '0'),
(15, 6, 8, '25-08-2023', 0, 0, 2, '02:05:00', '0');

--
-- Índices para tablas volcadas
--

--
-- Indices de la tabla `tblanotacion`
--
ALTER TABLE `tblanotacion`
  ADD PRIMARY KEY (`cons`);

--
-- Indices de la tabla `tblequipo`
--
ALTER TABLE `tblequipo`
  ADD PRIMARY KEY (`cons`);

--
-- Indices de la tabla `tblfaltas`
--
ALTER TABLE `tblfaltas`
  ADD PRIMARY KEY (`cons`);

--
-- Indices de la tabla `tbljuez`
--
ALTER TABLE `tbljuez`
  ADD PRIMARY KEY (`cons`);

--
-- Indices de la tabla `tbljugador`
--
ALTER TABLE `tbljugador`
  ADD PRIMARY KEY (`documento`);

--
-- Indices de la tabla `tblpartido`
--
ALTER TABLE `tblpartido`
  ADD PRIMARY KEY (`cons`);

--
-- AUTO_INCREMENT de las tablas volcadas
--

--
-- AUTO_INCREMENT de la tabla `tblanotacion`
--
ALTER TABLE `tblanotacion`
  MODIFY `cons` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=6;

--
-- AUTO_INCREMENT de la tabla `tblequipo`
--
ALTER TABLE `tblequipo`
  MODIFY `cons` int(2) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=14;

--
-- AUTO_INCREMENT de la tabla `tblfaltas`
--
ALTER TABLE `tblfaltas`
  MODIFY `cons` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=10;

--
-- AUTO_INCREMENT de la tabla `tbljuez`
--
ALTER TABLE `tbljuez`
  MODIFY `cons` int(2) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=4;

--
-- AUTO_INCREMENT de la tabla `tbljugador`
--
ALTER TABLE `tbljugador`
  MODIFY `documento` int(4) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=105;

--
-- AUTO_INCREMENT de la tabla `tblpartido`
--
ALTER TABLE `tblpartido`
  MODIFY `cons` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=16;
COMMIT;