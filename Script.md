USE [MaximosyMinimos]
GO
/****** Object:  Table [dbo].[ArtAlm]    Script Date: 9/17/2021 5:53:21 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ArtAlm](
	[Almacen] [varchar](10) NOT NULL,
	[Articulo] [varchar](15) NOT NULL,
	[Minimo] [int] NULL,
	[Maximo] [int] NULL,
	[PuntoOrden] [int] NULL,
	[FechaInsercioN] [date] NULL,
	[UsuarioInsercion] [varchar](15) NULL,
	[FechaModificacion] [datetime] NULL,
	[UsuarioModificacion] [varchar](15) NULL,
 CONSTRAINT [PK_ArtmAlm] PRIMARY KEY CLUSTERED 
(
	[Almacen] ASC,
	[Articulo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
/****** Object:  Table [dbo].[ArtAlm_Log]    Script Date: 9/17/2021 5:53:21 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE TABLE [dbo].[ArtAlm_Log](
	[Almacen] [varchar](10) NOT NULL,
	[Articulo] [varchar](15) NOT NULL,
	[Minimo] [int] NULL,
	[Maximo] [int] NULL,
	[PuntoOrden] [int] NULL,
	[FechaInsercion] [date] NULL,
	[UsuarioInsercion] [varchar](15) NULL,
 CONSTRAINT [PK_ArtAml_Log] PRIMARY KEY CLUSTERED 
(
	[Almacen] ASC,
	[Articulo] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, IGNORE_DUP_KEY = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON, OPTIMIZE_FOR_SEQUENTIAL_KEY = OFF) ON [PRIMARY]
) ON [PRIMARY]
GO
ALTER TABLE [dbo].[ArtAlm] ADD  DEFAULT (getdate()) FOR [FechaInsercioN]
GO
ALTER TABLE [dbo].[ArtAlm] ADD  DEFAULT (suser_sname()) FOR [UsuarioInsercion]
GO
ALTER TABLE [dbo].[ArtAlm] ADD  DEFAULT (getdate()) FOR [FechaModificacion]
GO
ALTER TABLE [dbo].[ArtAlm] ADD  DEFAULT (suser_sname()) FOR [UsuarioModificacion]
GO
ALTER TABLE [dbo].[ArtAlm_Log]  WITH CHECK ADD FOREIGN KEY([Almacen], [Articulo])
REFERENCES [dbo].[ArtAlm] ([Almacen], [Articulo])
GO
ALTER TABLE [dbo].[ArtAlm]  WITH NOCHECK ADD  CONSTRAINT [chk_PuntoOrden] CHECK  (([PuntoOrden]>=(0) AND [PuntoOrden]<=(2)))
GO
ALTER TABLE [dbo].[ArtAlm] CHECK CONSTRAINT [chk_PuntoOrden]
GO
/****** Object:  StoredProcedure [dbo].[sp_BulkUpdate]    Script Date: 9/17/2021 5:53:21 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO

CREATE PROCEDURE [dbo].[sp_BulkUpdate]
AS
BEGIN
UPDATE ArtAlm 
SET 
Almacen = T.Almacen,
Articulo = T.Articulo,
Minimo = T.Minimo,
Maximo = T.Maximo,
PuntoOrden = t.PuntoOrden,
FechaModificacion = CURRENT_TIMESTAMP,
UsuarioModificacion =  SYSTEM_USER
FROM ArtAlm A
JOIN  ##tmpUpdate T
ON A.Almacen = T.Almacen and A.Articulo = T.Articulo


	SET NOCOUNT ON;
DROP TABLE ##tmpUpdate
END
GO
/****** Object:  StoredProcedure [dbo].[sp_fil]    Script Date: 9/17/2021 5:53:21 PM ******/
SET ANSI_NULLS ON
GO
SET QUOTED_IDENTIFIER ON
GO
CREATE PROCEDURE [dbo].[sp_fil]
(
@Almacen VARCHAR(6)= null ,
@Articulo VARCHAR(10)= null,
@Fecha DATE = null,
@PuntoOrden INT= null,

@StatementType VARCHAR(10)= null
)
AS
BEGIN

IF @StatementType = 'ALMACEN'

BEGIN
set statistics time on
SELECT * FROM ArtAlm_Log 
WHERE  Almacen = @Almacen
SELECT * FROM ArtAlm
set statistics time off
END

ELSE IF @StatementType = 'ARTICULO'
BEGIN
set statistics time on
SELECT * FROM ArtAlm_Log 
WHERE  Articulo = @Articulo
SELECT * FROM ArtAlm
set statistics time off
END

ELSE IF @StatementType = 'PUNTO'
BEGIN
set statistics time on
SELECT * FROM ArtAlm_Log 
WHERE  PuntoOrden = @PuntoOrden
SELECT * FROM ArtAlm
set statistics time off
END

ELSE IF @StatementType = 'FECHA'
BEGIN
set statistics time on
SELECT * FROM ArtAlm_Log 
WHERE  FechaInsercion = @Fecha
SELECT * FROM ArtAlm
set statistics time off
END
ELSE IF @StatementType = 'Historial'
BEGIN
SELECT Almacen,Articulo,PuntoOrden,UsuarioInsercion, FechaInsercion, UsuarioModificacion, FechaModificacion  
FROM ArtAlm 
set statistics time off
END

ELSE 
BEGIN
SELECT A.Almacen , A.Articulo , A.Minimo,  A.Maximo , A.PuntoOrden 
FROM ArtAlm A 
END
END
GO
