# Mobility-Emissions-in-Europe
transport emissions car usage vs public transport sustainability trends
emissions over time
country comparison
climate policy
IPCC topics
import pandas as pd
import matplotlib.pyplot as plt

data = {
    "year": [2000, 2005, 2010, 2015, 2020],
    "emissions": [120, 130, 125, 110, 95]
}

df = pd.DataFrame(data)

plt.plot(df["year"], df["emissions"])
plt.title("Transport Emissions Trend")
plt.xlabel("Year")
plt.ylabel("CO2 Emissions Index")
plt.show()
