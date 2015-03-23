### Updated Pandas function
    #Crispy
    import pandas as pd
    filename = 'worldcitiespop.txt'
    data = pd.read_csv(filename)
    population=array(data.Population)
    popDF=pd.DataFrame(population)
    popDF.describe()