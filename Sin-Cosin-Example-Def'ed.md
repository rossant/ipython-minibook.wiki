    #Crispy
    def grid():
        import pandas as pd
        import numpy as np
        x=np.random.randn(1000)
        y=np.random.randn(1000)
        matplotlib.rcParams['axes.color_cycle']=['r','k','c']
        matplotlib.pyplot.plot(x, np.sin(x), '-r', label='sin')
        matplotlib.pyplot.plot(x, np.cos(x), '--g', label='cosin')
        matplotlib.pyplot.xticks([-10,0,10])
        matplotlib.pyplot.yticks([-1,0,1])
        matplotlib.pyplot.ylim(-2,2)
        matplotlib.pyplot.legend()
        matplotlib.pyplot.grid()

