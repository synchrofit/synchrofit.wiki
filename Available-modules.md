% In short, `synchrofit` fits any of the models described in [Theory](#theory) to a multi-frequency radio spectrum. This is carried out in a number of functions, which are described below.<br />

`synchrofit` offers a variety of modules that will: perform the spectral fitting, develop spectral models based on these fits, calculate spectral ages, as well as provide handy functions to visualise the results. 

### spectral_fitter
Model fitting is performed by the `spectral_fitter` function, which uses an adaptive maximum likelihood algorithm to fit the observed radio spectrum; the adaptive mesh is customisable for either optimal precision or computational efficiency. In this way, the spectral index, break frequency and remnant fraction are estimated. Uncertainties on each parameter are quantified by taking the standard deviation of its marginal distribution. `spectral_fitter` is setup as follows:
```
spectral_fitter(frequency : (list, np.ndarray), luminosity : (list, np.ndarray), dluminosity : (list, np.ndarray), \
    fit_type : str, n_breaks=31, break_range=[8,11], n_injects=31, inject_range=[2.01,2.99], n_remnants=31, \
    remnant_range=[0,1], n_iterations=3, b_field=None, redshift=None, write_model=False, work_dir=None, save_prefix=None):
    
    (usage) Finds the optimal fit for a radio spectrum modelled by either the JP, KP or CI model.
    
    Parameters
    ----------
    frequency       : an input list of frequencies (Hz).

    luminosity      : an input list of flux densities (Jy).

    dluminosity     : an input list of flux density uncertainties (Jy).

    fit_type        : the spectral model, must be one of [KP, TKP, JP, TJP, CI, TCI].

    n_breaks        : number of increments with which to sample the break frequency range.

    break_range     : accepted range for the log(break_frequency) (log Hz).

    n_injects       : number of increments with which to sample the injection index range.

    inject_range    : accepted range for the energy injection index.

    n_remnants      : number of increments with which to sample the remnant ratio range.

    remnant_range   : accepted range for the remnant ratio.

    n_iterations    : number of iterations.

    b_field         : the magnetic field strength (T).

    redshift        : the cosmological redshift (dimensionless).

    Returns
    -------
    params : (tuple) fit_type, break_predict, dbreak_predict, inject_predict, dinject_predict, remnant_predict, dremnant_predict, normalisation
             fit_type         : the chosen model for fitting.
             break_predict    : the log break frequency (Hz).
             dbreak_predict   : the uncertainty in the log break frequency (Hz).
             inject_predict   : the energy injection index (dimensionless).
             dinject_predict  : the uncertainty in the energy injection index (dimensionless).
             remnant_predict  : the remnant fraction, e.g. the fractiononal inactive time (dimensionless).
             dremnant_predict : the uncertainty in the remnant fraction (dimensionless).
             normalisation    : the normalisation factor for correct scaling (dimensionless).
```

### spectral_model
Once you have determined the optimal fit, you might want to construct a model spectrum e.g. to compare the observed and model data, or to simulate the model over a range of frequencies to visualize on a plot. This is performed using the `spectral_model` function which takes the parameters estimated by `spectral_fitter` and simulates the model spectrum. `spectral_model` uses the uncertainties in each free parameter and estimates the uncertainties in the model using a standard Monte-Carlo approach.
```
spectral_model(params : tuple, frequency : (list, np.ndarray), mc_length=500, err_width=2, \
    b_field=None, redshift=None, work_dir=None, write_model=False, save_prefix=None):

    (usage) Uses the optimized parameters to return a 1darray of model flux densities for a given frequency list. 
            Uncertainties on the model are calculated via Monte-Carlo simulation.
    
    Parameters
    ----------
    params        : (tuple) fit_type, break_predict, dbreak_predict, inject_predict, dinject_predict, remnant_predict, dremnant_predict, normalisation
                    fit_type         : the chosen model for fitting.
                    break_predict    : the log break frequency (Hz).
                    dbreak_predict   : the uncertainty in the log break frequency (Hz).
                    inject_predict   : the energy injection index (dimensionless).
                    dinject_predict  : the uncertainty in the energy injection index (dimensionless).
                    remnant_predict  : the remnant fraction, e.g. the fractiononal inactive time (dimensionless).
                    dremnant_predict : the uncertainty in the remnant fraction (dimensionless).
                    normalisation    : the normalisation factor for correct scaling (dimensionless).
    
    frequency     : a list of observed frequencies.
    
    mc_length     : number of MC iterations used for uncertainty estimation
    
    err_width     : The width of the uncertainty envelope in the model
    
    work_dir      : if not None, writes outputs to this directory
    
    write_model   : if True, writes outputs

        
    Returns
    -------
    model_data_tuple : a tuple containing (model_data, err_model_data, model_data_min, model_data_max)
                         model_data     : a list of model flux densities
                         err_model_data : a list of model flux density uncertainties
                         model_data_min : a list of the lower-bound model flux densities
                         model_data_max : a list of the upper-bound model flux densities
```

### spectral_ages
An optional feature of `synchrofit` is to evaluate the spectral age using the parameters estimated by `spectral_fitter`. This is perfomed by the `spectral_ages` function, which is based upon Equation 4 of [Turner et al (2018)](https://ui.adsabs.harvard.edu/abs/2018MNRAS.476.2522T/abstract). 
```
spectral_ages(params : tuple, b_field : float, redshift : float):

    (usage) Derives the total, active and inactive spectral age using the break frequency, quiescent fraction, magnetic field strength and redshift.
    
    parameters
    ----------
    params   : a tuple containing (fit_type, break_frequency, remnant_fraction)
               fit_type         : the spectral model, must be one of [KP, TKP, JP, TJP, CI, TCI].
               break_frequency  : the break frequency in Hz.
               remnant_fraction : the fraction of time spent inactive (if the source is active, set this parameter to zero).
               
    b_field  :  magnetic field strength (T).
    
    redshift :  cosmological redshift (dimensionless).

    Returns
    -------
    spectral_ages : a tuple containing (tau, t_on, t_off)
                    tau   : total spectral age in Myr
                    t_on  : duration of the active phase in Myr
                    t_off : duration of the inactive phase in Myr (returns zero if the source is active)
```
Note, only the CI-off model will return a non-zero value for `t_off`. 

### Private functions
The functions `__spectral_models_standard` and `__spectral_models_tribble` are private functions that contain the standard and Tribble forms of the spectral models described in [Theory](#theory). These functions are not accessed directly in expected workflow for the package.
```
__spectral_models_standard(frequency : (list, np.ndarray), luminosity : (list, np.ndarray), fit_type : str, break_frequency : float,
     injection_index : float, remnant_ratio : float, normalisation : float, bessel_x, bessel_F):
     
    (usage) The standard forms of the JP, KP and CI models.  
    
    Parameters
    ----------
    frequency       : an input list of frequencies (Hz).

    luminosity      : an input list of flux densities (Jy).

    fit_type        : the spectral model, must be one of [KP, JP, CI].

    break_frequency : the break frequency (Hz).

    injection_index : the energy injection index, s. (dimensionless).

    remnant_ratio   : the remnant fraction, e.g. the fractional inactive time (dimensionless).

    normalisation   : the normalisation factor (dimensionless).
        
    Returns
    -------
    luminosity_predict : fitted flux density for given frequency list

    normalisation      : normalisation factor for correct scaling of 
```

`spectral_models_tribble` is setup identical to this, however with the inclusion of the magnetic field strength and redshift, e.g:
```
__spectral_models_tribble(frequency, luminosity, fit_type : str, b_field : float, redshift : float, \
    break_frequency : float, injection_index : float, remnant_ratio : float, normalisation : float, bessel_x, bessel_F)

    b_field         : the magnetic field strength (T)

    redshift        : the cosmological redshift (dimensionless)
```