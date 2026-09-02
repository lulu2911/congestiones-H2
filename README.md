# congestiones-H2
Código que permite identificar los casos que se atribuyen a H2. Retraso en la salida del viaje.
import pandas as pd
import numpy as np
import os

# ===============================
# CARGA DE ARCHIVO
# ===============================
RUTA_ARCHIVO = r"C:\Users\ferna\Downloads\viajes.xlsx"
df = pd.read_excel(RUTA_ARCHIVO)

# ===============================
# 1. CONVERSIONES
# ===============================

# Fecha
df["Fecha"] = pd.to_datetime(df["Fecha"], dayfirst=True, errors="coerce")

# -------------------------------
# Convertir horas a fracción del día
# -------------------------------

def hora_a_fraccion(valor):
    if pd.isna(valor):
        return np.nan

    # Si viene como datetime.time
    if hasattr(valor, "hour"):
        return (valor.hour*3600 + valor.minute*60 + valor.second) / 86400

    # Si viene como texto
    try:
        t = pd.to_datetime(str(valor), format="%H:%M", errors="coerce")
        if pd.isna(t):
            t = pd.to_datetime(str(valor), errors="coerce")
        return (t.hour*3600 + t.minute*60 + t.second) / 86400
    except:
        return np.nan


for col in ["Hora Referencia", "Hora real inicio", "Hora real fin"]:
    df[col + "_fd"] = df[col].apply(hora_a_fraccion)


# -------------------------------
# Convertir duraciones robustamente
# -------------------------------

def convertir_duracion(valor):

    if pd.isna(valor):
        return pd.NaT

    # Si ya es Timedelta
    if isinstance(valor, pd.Timedelta):
        return valor

    # Si es datetime.time
    if hasattr(valor, "hour"):
        return pd.Timedelta(
            hours=valor.hour,
            minutes=valor.minute,
            seconds=valor.second
        )

    # Si es número (decimal Excel)
    if isinstance(valor, (int, float)):
        return pd.Timedelta(days=valor)

    # Si es string
    try:
        return pd.to_timedelta(str(valor))
    except:
        return pd.NaT


for col in ["DurTeor", "DurRef", "DurReal"]:
    df[col] = df[col].apply(convertir_duracion)


# ===============================
# 2. ORDEN Y BLOQUE
# ===============================

df = df.sort_values(["Fecha", "Linea", "Coche", "ViajeLinea"]).reset_index(drop=True)

df["Bloque"] = (
    df["Fecha"].astype(str) + "_" +
    df["Linea"].astype(str) + "_" +
    df["Coche"].astype(str)
)

df["Marca"] = None

DIEZ_MIN = 600  # segundos


# ===============================
# 3. LOGICA H2
# ===============================

for bloque, grupo in df.groupby("Bloque"):

    grupo = grupo.sort_values("ViajeLinea")

    for idx in grupo.index:

        fila = df.loc[idx]

        # Identificar viaje eliminado por congestión
        if (
            fila["Eliminado"] == "Eliminado"
            and fila["Descripcion"] == "Congestion vehicular"
        ):

            viaje_actual = fila["ViajeLinea"]

            # -----------------------------------
            # CASO 1: eliminado = 2
            # -----------------------------------
            if viaje_actual == 2:

                anterior = grupo[grupo["ViajeLinea"] == 1]

                if not anterior.empty:

                    ant_idx = anterior.index[0]

                    duracion_seg = (
                        df.loc[ant_idx, "Hora real fin_fd"]
                        - df.loc[ant_idx, "Hora real inicio_fd"]
                    ) * 86400

                    if (
                        pd.notna(duracion_seg)
                        and duracion_seg >= DIEZ_MIN
                        and df.loc[ant_idx, "DurReal"]
                        <= df.loc[ant_idx, "DurRef"]
                    ):
                        df.loc[idx, "Marca"] = "H2"

            # -----------------------------------
            # CASO 2: eliminado >= 3
            # -----------------------------------
            elif viaje_actual >= 3:

                v1 = grupo[grupo["ViajeLinea"] == viaje_actual - 1]
                v2 = grupo[grupo["ViajeLinea"] == viaje_actual - 2]

                if not v1.empty and not v2.empty:

                    idx_v1 = v1.index[0]
                    idx_v2 = v2.index[0]

                    # VALIDACION 1
                    diff_ref_seg = abs(
                        df.loc[idx_v2, "Hora real fin_fd"]
                        - df.loc[idx_v1, "Hora Referencia_fd"]
                    ) * 86400

                    cond1 = (
                        pd.notna(diff_ref_seg)
                        and diff_ref_seg < DIEZ_MIN
                        and df.loc[idx_v2, "DurReal"]
                        < df.loc[idx_v2, "DurRef"]
                    )

                    # VALIDACION 2
                    duracion_v1_seg = (
                        df.loc[idx_v1, "Hora real fin_fd"]
                        - df.loc[idx_v1, "Hora real inicio_fd"]
                    ) * 86400

                    cond2 = (
                        pd.notna(duracion_v1_seg)
                        and duracion_v1_seg >= DIEZ_MIN
                        and df.loc[idx_v1, "DurReal"]
                        <= df.loc[idx_v1, "DurRef"]
                    )

                    if cond1 and cond2:
                        df.loc[idx, "Marca"] = "H2"


# ===============================
# 4. GUARDAR EN DESCARGAS
# ===============================

ruta_descargas = os.path.join(os.path.expanduser("~"), "Downloads")
ruta_salida = os.path.join(ruta_descargas, "viajes_marcado_H2.xlsx")

df.to_excel(ruta_salida, index=False)

print("Archivo guardado en:")
print(ruta_salida)
