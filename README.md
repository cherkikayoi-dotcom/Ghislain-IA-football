

import streamlit as st
import math

st.set_page_config(
    page_title="GHISLAIN AI FOOTBALL",
    page_icon="⚽",
    layout="wide"
)

st.markdown("""
<style>
.stApp {
    background: linear-gradient(135deg, #00152e, #003b70);
    color: white;
}
h1, h2, h3, p, label {
    color: white !important;
}
.stButton button {
    background: #007bff;
    color: white;
    border-radius: 12px;
    font-weight: bold;
    width: 100%;
}
</style>
""", unsafe_allow_html=True)

st.title("⚽ GHISLAIN AI FOOTBALL")
st.subheader("Intelligence artificielle d'analyse du football")
st.write("Bienvenue dans ton assistant intelligent de football.")

st.divider()

st.header("📊 Analyse d'un match")

col1, col2 = st.columns(2)

with col1:
    equipe1 = st.text_input("Première équipe")
    attaque1 = st.number_input(
        "Buts marqués par match",
        min_value=0.0, max_value=10.0, value=1.5
    )
    defense1 = st.number_input(
        "Buts encaissés par match",
        min_value=0.0, max_value=10.0, value=1.0
    )

with col2:
    equipe2 = st.text_input("Deuxième équipe")
    attaque2 = st.number_input(
        "Buts marqués par match",
        min_value=0.0, max_value=10.0, value=1.2
    )
    defense2 = st.number_input(
        "Buts encaissés par match",
        min_value=0.0, max_value=10.0, value=1.3
    )

def poisson(lam, buts):
    return (math.exp(-lam) * lam**buts) / math.factorial(buts)

if st.button("🚀 ANALYSER LE MATCH"):

    if not equipe1.strip() or not equipe2.strip():
        st.warning("Entre les noms des deux équipes.")

    else:
        # Estimation simple des buts attendus
        xg1 = (attaque1 + defense2) / 2
        xg2 = (attaque2 + defense1) / 2

        # Distribution des scores de 0 à 10 buts
        scores = []
        victoire1 = 0
        nul = 0
        victoire2 = 0

        for i in range(11):
            for j in range(11):
                proba = poisson(xg1, i) * poisson(xg2, j)
                scores.append((proba, i, j))

                if i > j:
                    victoire1 += proba
                elif i == j:
                    nul += proba
                else:
                    victoire2 += proba

        total = victoire1 + nul + victoire2

        victoire1 = victoire1 / total * 100
        nul = nul / total * 100
        victoire2 = victoire2 / total * 100

        meilleur_score = max(scores, key=lambda x: x[0])

        st.divider()
        st.header("📈 Résultats de l'analyse")

        st.subheader(f"{equipe1} VS {equipe2}")

        c1, c2, c3 = st.columns(3)

        c1.metric("Victoire " + equipe1, f"{victoire1:.1f}%")
        c2.metric("Match nul", f"{nul:.1f}%")
        c3.metric("Victoire " + equipe2, f"{victoire2:.1f}%")

        st.divider()

        st.subheader("⚽ Estimation des buts")

        c1, c2 = st.columns(2)
        c1.metric(equipe1, f"{xg1:.2f} buts")
        c2.metric(equipe2, f"{xg2:.2f} buts")

        st.subheader("🏆 Score le plus probable")
        st.success(
            f"{equipe1} {meilleur_score[1]} - "
            f"{meilleur_score[2]} {equipe2}"
        )

        st.caption(
            "Modèle statistique simplifié. "
            "Les résultats sont des estimations et non des certitudes."
        )

st.divider()

st.caption("GHISLAIN AI FOOTBALL © 2026 | Créé par Ghislain")
