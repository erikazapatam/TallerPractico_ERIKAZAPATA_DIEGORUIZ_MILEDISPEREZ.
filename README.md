USE [master]
GO
/****** Object:  Database [proyectos_informaticos]    Script Date: 28/09/2025 16:22:35 ******/
CREATE DATABASE [proyectos_informaticos]
 CONTAINMENT = NONE
 ON  PRIMARY 
( NAME = N'proyectos_informaticos', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\proyectos_informaticos.mdf' , SIZE = 8192KB , MAXSIZE = UNLIMITED, FILEGROWTH = 65536KB )
 LOG ON 
( NAME = N'proyectos_informaticos_log', FILENAME = N'C:\Program Files\Microsoft SQL Server\MSSQL16.MSSQLSERVER\MSSQL\DATA\proyectos_informaticos_log.ldf' , SIZE = 8192KB , MAXSIZE = 2048GB , FILEGROWTH = 65536KB )
 WITH CATALOG_COLLATION = DATABASE_DEFAULT, LEDGER = OFF
GO
ALTER DATABASE [proyectos_informaticos] SET COMPATIBILITY_LEVEL = 160
GO
IF (1 = FULLTEXTSERVICEPROPERTY('IsFullTextInstalled'))
begin
EXEC [proyectos_informaticos].[dbo].[sp_fulltext_database] @action = 'enable'
end
GO
ALTER DATABASE [proyectos_informaticos] SET ANSI_NULL_DEFAULT OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET ANSI_NULLS OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET ANSI_PADDING OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET ANSI_WARNINGS OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET ARITHABORT OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET AUTO_CLOSE OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET AUTO_SHRINK OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET AUTO_UPDATE_STATISTICS ON 
GO
ALTER DATABASE [proyectos_informaticos] SET CURSOR_CLOSE_ON_COMMIT OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET CURSOR_DEFAULT  GLOBAL 
GO
ALTER DATABASE [proyectos_informaticos] SET CONCAT_NULL_YIELDS_NULL OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET NUMERIC_ROUNDABORT OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET QUOTED_IDENTIFIER OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET RECURSIVE_TRIGGERS OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET  ENABLE_BROKER 
GO
ALTER DATABASE [proyectos_informaticos] SET AUTO_UPDATE_STATISTICS_ASYNC OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET DATE_CORRELATION_OPTIMIZATION OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET TRUSTWORTHY OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET ALLOW_SNAPSHOT_ISOLATION OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET PARAMETERIZATION SIMPLE 
GO
ALTER DATABASE [proyectos_informaticos] SET READ_COMMITTED_SNAPSHOT OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET HONOR_BROKER_PRIORITY OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET RECOVERY FULL 
GO
ALTER DATABASE [proyectos_informaticos] SET  MULTI_USER 
GO
ALTER DATABASE [proyectos_informaticos] SET PAGE_VERIFY CHECKSUM  
GO
ALTER DATABASE [proyectos_informaticos] SET DB_CHAINING OFF 
GO
ALTER DATABASE [proyectos_informaticos] SET FILESTREAM( NON_TRANSACTED_ACCESS = OFF ) 
GO
ALTER DATABASE [proyectos_informaticos] SET TARGET_RECOVERY_TIME = 60 SECONDS 
GO
ALTER DATABASE [proyectos_informaticos] SET DELAYED_DURABILITY = DISABLED 
GO
ALTER DATABASE [proyectos_informaticos] SET ACCELERATED_DATABASE_RECOVERY = OFF  
GO
EXEC sys.sp_db_vardecimal_storage_format N'proyectos_informaticos', N'ON'
GO
ALTER DATABASE [proyectos_informaticos] SET QUERY_STORE = ON
GO
ALTER DATABASE [proyectos_informaticos] SET QUERY_STORE (OPERATION_MODE = READ_WRITE, CLEANUP_POLICY = (STALE_QUERY_THRESHOLD_DAYS = 30), DATA_FLUSH_INTERVAL_SECONDS = 900, INTERVAL_LENGTH_MINUTES = 60, MAX_STORAGE_SIZE_MB = 1000, QUERY_CAPTURE_MODE = AUTO, SIZE_BASED_CLEANUP_MODE = AUTO, MAX_PLANS_PER_QUERY = 200, WAIT_STATS_CAPTURE_MODE = ON)
GO
USE [proyectos_informaticos]
GO
/****** Object:  User [UsuarioPrueba]    Script Date: 28/09/2025 16:22:35 ******/
CREATE USER [UsuarioPrueba] FOR LOGIN [UsuarioPrueba] WITH DEFAULT_SCHEMA=[dbo]
GO
/****** Object:  User [UsuarioEvidencia]    Script Date: 28/09/2025 16:22:35 ******/
CREATE USER [UsuarioEvidencia] FOR LOGIN [UsuarioEvidencia] WITH DEFAULT_SCHEMA=[dbo]
GO
/****** Object:  User [usuario_prueba]    Script Date: 28/09/2025 16:22:35 ******/
CREATE USER [usuario_prueba] FOR LOGIN [usuario_prueba] WITH DEFAULT_SCHEMA=[dbo]
GO
/****** Object:  User [usuario_evidencia]    Script Date: 28/09/2025 16:22:35 ******/
CREATE USER [usuario_evidencia] FOR LOGIN [usuario_evidencia] WITH DEFAULT_SCHEMA=[dbo]
GO
/****** Object:  User [erika]    Script Date: 28/09/2025 16:22:35 ******/
CREATE USER [erika] FOR LOGIN [erika] WITH DEFAULT_SCHEMA=[erika]
GO
/****** Object:  DatabaseRole [rol_escritura]    Script Date: 28/09/2025 16:22:35 ******/
CREATE ROLE [rol_escritura]
GO
ALTER ROLE [rol_escritura] ADD MEMBER [UsuarioEvidencia]
GO
ALTER ROLE [db_datareader] ADD MEMBER [UsuarioEvidencia]
GO
ALTER ROLE [db_owner] ADD MEMBER [erika]
GO
ALTER ROLE [db_accessadmin] ADD MEMBER [erika]
GO
ALTER ROLE [db_securityadmin] ADD MEMBER [erika]
GO
ALTER ROLE [db_ddladmin] ADD MEMBER [erika]
GO
ALTER ROLE [db_backupoperator] ADD MEMBER [erika]
GO
ALTER ROLE [db_datareader] ADD MEMBER [erika]
GO
ALTER ROLE [db_datawriter] ADD MEMBER [erika]
GO
ALTER ROLE [db_denydatareader] ADD MEMBER [erika]
GO
ALTER ROLE [db_denydatawriter] ADD MEMBER [erika]
GO
/****** Object:  Schema [erika]    Script Date: 28/09/2025 16:22:35 ******/
CREATE SCHEMA [erika]
GO
/****** Object:  UserDefinedFunction [dbo].[fn_costo_promedio_hora]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE FUNCTION [dbo].[fn_costo_promedio_hora]
(
    @proyecto_id INT
)
RETURNS DECIMAL(12,2)
AS
BEGIN
    DECLARE @presupuesto DECIMAL(12,2), @horas INT, @resultado DECIMAL(12,2);

    SELECT @presupuesto = presupuesto, @horas = horas
    FROM proyectos
    WHERE proyecto_id = @proyecto_id;

    SET @resultado = CASE WHEN @horas > 0 THEN @presupuesto / @horas ELSE 0 END;

    RETURN @resultado;
END;
GO
/****** Object:  Table [dbo].[copia_actualizados_docentes]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[copia_actualizados_docentes](
	[docente_id] [int] NULL,
	[numero_documento] [varchar](20) NULL,
	[nombres] [varchar](100) NULL,
	[titulo] [varchar](100) NULL,
	[anios_experiencia] [int] NULL,
	[direccion] [varchar](200) NULL,
	[tipo_docente] [varchar](50) NULL,
	[fecha_actualizacion] [datetime] NULL
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[copia_actualizados_proyectos]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[copia_actualizados_proyectos](
	[proyecto_id] [int] NULL,
	[nombre] [varchar](100) NULL,
	[descripcion] [varchar](255) NULL,
	[fecha_inicial] [date] NULL,
	[fecha_final] [date] NULL,
	[presupuesto] [decimal](12, 2) NULL,
	[horas] [int] NULL,
	[fecha_actualizacion] [datetime] NULL
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[copia_eliminados_docentes]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[copia_eliminados_docentes](
	[docente_id] [int] NULL,
	[numero_documento] [varchar](20) NULL,
	[nombres] [varchar](100) NULL,
	[titulo] [varchar](100) NULL,
	[anios_experiencia] [int] NULL,
	[direccion] [varchar](200) NULL,
	[tipo_docente] [varchar](50) NULL,
	[fecha_eliminacion] [datetime] NULL
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[docentes]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[docentes](
	[docente_id] [int] IDENTITY(1,1) NOT NULL,
	[numero_documento] [varchar](20) NOT NULL,
	[nombres] [varchar](100) NOT NULL,
	[titulo] [varchar](100) NULL,
	[anios_experiencia] [int] NULL,
	[direccion] [varchar](200) NULL,
	[tipo_docente] [varchar](50) NULL,
PRIMARY KEY CLUSTERED 
(
	[docente_id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[estudiantes]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[estudiantes](
	[estudiante_id] [int] IDENTITY(1,1) NOT NULL,
	[numero_documento] [varchar](20) NOT NULL,
	[nombres] [varchar](100) NOT NULL,
	[direccion] [varchar](200) NULL,
	[carrera] [varchar](100) NULL,
PRIMARY KEY CLUSTERED 
(
	[estudiante_id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[tabla_prueba]    Script Date: 28/09/2025 16:22:35 ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[tabla_prueba](
	[id] [int] IDENTITY(1,1) NOT NULL,
	[nombre] [nvarchar](100) NULL,
PRIMARY KEY CLUSTERED 
(
	[id] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
SET IDENTITY_INSERT [dbo].[docentes] ON 

INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (23, N'1001', N'Carlos Pérez', N'Ingeniero de Sistemas', 5, N'Calle 123', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (24, N'1002', N'María López', N'Doctora en Educación', 12, N'Carrera 45', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (25, N'1003', N'Juan Torres', N'Magíster en Matemáticas', 8, N'Avenida 7', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (26, N'1001', N'Carlos Pérez', N'Ingeniero de Sistemas', 5, N'Calle 123', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (27, N'1002', N'María López', N'Doctora en Educación', 12, N'Carrera 45', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (28, N'1003', N'Juan Torres', N'Magíster en Matemáticas', 8, N'Avenida 7', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (29, N'1001', N'Carlos Pérez', N'Ingeniero de Sistemas', 5, N'Calle 123', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (30, N'1002', N'María López', N'Doctora en Educación', 12, N'Carrera 45', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (31, N'1003', N'Juan Torres', N'Magíster en Matemáticas', 8, N'Avenida 7', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (32, N'1001', N'Carlos Pérez', N'Ingeniero de Sistemas', 5, N'Calle 123', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (33, N'1002', N'María López', N'Doctora en Educación', 12, N'Carrera 45', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (34, N'1003', N'Juan Torres', N'Magíster en Matemáticas', 8, N'Avenida 7', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (35, N'3001', N'Prueba Evidencia', N'Licenciado', 2, N'Calle 99', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (36, N'1001', N'Carlos Pérez', N'Ingeniero de Sistemas', 5, N'Calle 123', N'Planta')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (37, N'1002', N'María López', N'Doctora en Educación', 12, N'Carrera 45', N'Catedrático')
INSERT [dbo].[docentes] ([docente_id], [numero_documento], [nombres], [titulo], [anios_experiencia], [direccion], [tipo_docente]) VALUES (38, N'1003', N'Juan Torres', N'Magíster en Matemáticas', 8, N'Avenida 7', N'Planta')
SET IDENTITY_INSERT [dbo].[docentes] OFF
GO
SET IDENTITY_INSERT [dbo].[estudiantes] ON 

INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (1, N'DOC001', N'Juan Pérez', N'Calle Falsa 123', N'Ingeniería en Sistemas')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (2, N'DOC002', N'María López', N'Av. Central 45', N'Medicina')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (3, N'DOC003', N'Carlos Gómez', N'Cra. 12 #34-56', N'Derecho')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (4, N'DOC001', N'Juan Pérez', N'Calle Falsa 123', N'Ingeniería en Sistemas')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (5, N'DOC002', N'María López', N'Av. Central 45', N'Medicina')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (6, N'DOC003', N'Carlos Gómez', N'Cra. 12 #34-56', N'Derecho')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (7, N'2001', N'Ana Gómez', N'Calle 9', N'Ingeniería')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (8, N'2002', N'Luis Martínez', N'Carrera 12', N'Matemáticas')
INSERT [dbo].[estudiantes] ([estudiante_id], [numero_documento], [nombres], [direccion], [carrera]) VALUES (9, N'2003', N'Sofía Rodríguez', N'Avenida 8', N'Educación')
SET IDENTITY_INSERT [dbo].[estudiantes] OFF
GO
SET IDENTITY_INSERT [dbo].[tabla_prueba] ON 

INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (2, N'Felipe')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (3, N'Laura')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (4, N'Mateo')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (6, N'Sebastián')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (7, N'Mariana')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (8, N'Luis')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (9, N'Valeria')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (20, N'PruebaUsuario')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (21, N'Camila')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (22, N'Diego')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (23, N'Valentina')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (24, N'Andrés')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (25, N'Juliana')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (26, N'Felipe')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (27, N'Isabella')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (28, N'Mateo')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (29, N'Laura')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (30, N'Sebastián')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (31, N'PruebaDenegada')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (32, N'PruebaDenegada')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (33, N'Ejemplo 1')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (34, N'Ejemplo 2')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (35, N'Ejemplo 3')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (36, N'Prueba Evidencia')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (37, N'Prueba Evidencia')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (38, N'Test')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (39, N'Test')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (40, N'Evidencia Insert')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (41, N'Evidencia Insert')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (42, N'Prueba Denegada')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (43, N'Prueba_usuario')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (44, N'Prueba identidad corregida')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (45, N'Prueba identidad corregida')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (46, N'Registro insertado por UsuarioPrueba')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (47, N'Registro insertado por UsuarioPrueba')
INSERT [dbo].[tabla_prueba] ([id], [nombre]) VALUES (48, N'Registro insertado por UsuarioPrueba')
SET IDENTITY_INSERT [dbo].[tabla_prueba] OFF
GO
ALTER TABLE [dbo].[copia_actualizados_docentes] ADD  DEFAULT (getdate()) FOR [fecha_actualizacion]
GO
ALTER TABLE [dbo].[copia_actualizados_proyectos] ADD  DEFAULT (getdate()) FOR [fecha_actualizacion]
GO
ALTER TABLE [dbo].[copia_eliminados_docentes] ADD  DEFAULT (getdate()) FOR [fecha_eliminacion]
GO
USE [master]
GO
ALTER DATABASE [proyectos_informaticos] SET  READ_WRITE 
GO
