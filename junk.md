
<!DOCTYPE html>

<html>
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" /><meta name="generator" content="Docutils 0.17.1: http://docutils.sourceforge.net/" />

    <title>Dolon &#8212; dolon  documentation</title>
    <link rel="stylesheet" type="text/css" href="_static/pygments.css" />
    <link rel="stylesheet" type="text/css" href="_static/alabaster.css" />
    <script data-url_root="./" id="documentation_options" src="_static/documentation_options.js"></script>
    <script src="_static/jquery.js"></script>
    <script src="_static/underscore.js"></script>
    <script src="_static/doctools.js"></script>
    <link rel="index" title="Index" href="genindex.html" />
    <link rel="search" title="Search" href="search.html" />
   
  <link rel="stylesheet" href="_static/custom.css" type="text/css" />
  
  
  <meta name="viewport" content="width=device-width, initial-scale=0.9, maximum-scale=0.9" />

  </head><body>
  

    <div class="document">
      <div class="documentwrapper">
        <div class="bodywrapper">
          

          <div class="body" role="main">
            
  <section id="dolon">
<h1>Dolon<a class="headerlink" href="#dolon" title="Permalink to this headline">¶</a></h1>
<div class="line-block">
<div class="line"><br /></div>
</div>
<p>dolon is a library that allows an application to send tracing messages to a
running instance of the mnemic service.</p>
<div class="toctree-wrapper compound">
</div>
<div class="line-block">
<div class="line"><br /></div>
</div>
</section>
<section id="installation">
<h1>Installation<a class="headerlink" href="#installation" title="Permalink to this headline">¶</a></h1>
<p>pip3 install dolon</p>
<div class="line-block">
<div class="line"><br /></div>
</div>
</section>
<section id="module-dolon.trace_client">
<span id="trace-client"></span><h1>Trace Client<a class="headerlink" href="#module-dolon.trace_client" title="Permalink to this headline">¶</a></h1>
<p>The trace client to record diagnostics.</p>
<dl class="py class">
<dt class="sig sig-object py" id="dolon.trace_client.PostgresDiagnostics">
<em class="property"><span class="pre">class</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">PostgresDiagnostics</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="o"><span class="pre">*</span></span><span class="n"><span class="pre">args</span></span></em>, <em class="sig-param"><span class="o"><span class="pre">**</span></span><span class="n"><span class="pre">kwargs</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.PostgresDiagnostics" title="Permalink to this definition">¶</a></dt>
<dd><p>Wraps memory diagnostics within an async context manager.</p>
<dl class="field-list simple">
<dt class="field-odd">Variables</dt>
<dd class="field-odd"><p><strong>conn_str</strong> (<em>str</em>) – The connection string to the database.</p>
</dd>
</dl>
<dl class="py method">
<dt class="sig sig-object py" id="dolon.trace_client.PostgresDiagnostics.dead_msgs">
<em class="property"><span class="pre">async</span> </em><span class="sig-name descname"><span class="pre">dead_msgs</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.PostgresDiagnostics.dead_msgs" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the number of dead messages in db.</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="dolon.trace_client.PostgresDiagnostics.dn_conn">
<em class="property"><span class="pre">async</span> </em><span class="sig-name descname"><span class="pre">dn_conn</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.PostgresDiagnostics.dn_conn" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the number of connections in db.</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="dolon.trace_client.PostgresDiagnostics.idle">
<em class="property"><span class="pre">async</span> </em><span class="sig-name descname"><span class="pre">idle</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.PostgresDiagnostics.idle" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the number of idle sessions in db.</p>
</dd></dl>

<dl class="py method">
<dt class="sig sig-object py" id="dolon.trace_client.PostgresDiagnostics.live_msgs">
<em class="property"><span class="pre">async</span> </em><span class="sig-name descname"><span class="pre">live_msgs</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.PostgresDiagnostics.live_msgs" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the number of live messages in db.</p>
</dd></dl>

</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.active_tasks">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">active_tasks</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.active_tasks" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the number of active tasks.</p>
<dl class="field-list simple">
<dt class="field-odd">Returns</dt>
<dd class="field-odd"><p>The number of active tasks.</p>
</dd>
<dt class="field-even">Return type</dt>
<dd class="field-even"><p>int</p>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.cpu_percent">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">cpu_percent</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.cpu_percent" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the percent of CPU usage.</p>
<dl class="field-list simple">
<dt class="field-odd">Returns</dt>
<dd class="field-odd"><p>The percent of CPU usage.</p>
</dd>
<dt class="field-even">Return type</dt>
<dd class="field-even"><p>float</p>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.mem_allocation">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">mem_allocation</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.mem_allocation" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the size of the allocated memory in Mb.</p>
<p>Assumes that the client code has already called tracemalloc.start().</p>
<dl class="field-list simple">
<dt class="field-odd">Returns</dt>
<dd class="field-odd"><p>The memory allocation in MB.</p>
</dd>
<dt class="field-even">Return type</dt>
<dd class="field-even"><p>float</p>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.memory_use">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">memory_use</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.memory_use" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the virtual memory percentage usage.</p>
<dl class="field-list simple">
<dt class="field-odd">Returns</dt>
<dd class="field-odd"><p>The percent of virtual memory usage.</p>
</dd>
<dt class="field-even">Return type</dt>
<dd class="field-even"><p>float</p>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.start_tracer">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">start_tracer</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">app_name</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">frequency</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">host</span></span></em>, <em class="sig-param"><span class="n"><span class="pre">port</span></span></em>, <em class="sig-param"><span class="o"><span class="pre">*</span></span><span class="n"><span class="pre">diagnostics</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.start_tracer" title="Permalink to this definition">¶</a></dt>
<dd><p>Starts a tracer.</p>
<p>Any exception that will be caught will stop the application.</p>
<p>Note that all the profile-able functions will be added to diagnostics
automatically.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters</dt>
<dd class="field-odd"><ul class="simple">
<li><p><strong>app_name</strong> (<em>str</em>) – The application name that will tag the trace.</p></li>
<li><p><strong>frequency</strong> (<em>int</em>) – The sleep interval between consecutive traces.</p></li>
<li><p><strong>port</strong> (<em>int</em>) – The port to listen for messages.</p></li>
<li><p><strong>diagnostics</strong> – The diagnostic functions to record.</p></li>
</ul>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.trace_client.virtual_memory_percent">
<em class="property"><span class="pre">async</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.trace_client.</span></span><span class="sig-name descname"><span class="pre">virtual_memory_percent</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.trace_client.virtual_memory_percent" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns the percent of virtual memory usage.</p>
<dl class="field-list simple">
<dt class="field-odd">Returns</dt>
<dd class="field-odd"><p>The percent of virtual memory usage.</p>
</dd>
<dt class="field-even">Return type</dt>
<dd class="field-even"><p>float</p>
</dd>
</dl>
</dd></dl>

<div class="line-block">
<div class="line"><br /></div>
</div>
</section>
<section id="module-dolon.profiler">
<span id="profiler"></span><h1>Profiler<a class="headerlink" href="#module-dolon.profiler" title="Permalink to this headline">¶</a></h1>
<p>Implements the function profiler.</p>
<dl class="py function">
<dt class="sig sig-object py" id="dolon.profiler.clear">
<span class="sig-prename descclassname"><span class="pre">dolon.profiler.</span></span><span class="sig-name descname"><span class="pre">clear</span></span><span class="sig-paren">(</span><span class="sig-paren">)</span><a class="headerlink" href="#dolon.profiler.clear" title="Permalink to this definition">¶</a></dt>
<dd><p>Removes all the profiling functions.</p>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.profiler.get_profiling_functions">
<span class="sig-prename descclassname"><span class="pre">dolon.profiler.</span></span><span class="sig-name descname"><span class="pre">get_profiling_functions</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">use_async</span></span><span class="o"><span class="pre">=</span></span><span class="default_value"><span class="pre">False</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#dolon.profiler.get_profiling_functions" title="Permalink to this definition">¶</a></dt>
<dd><p>Returns all the available profiling functions.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters</dt>
<dd class="field-odd"><p><strong>use_async</strong> (<em>bool</em>) – If true the returned functions will be async.</p>
</dd>
<dt class="field-even">Returns</dt>
<dd class="field-even"><p>A list of sync/ async async functions one for each function to
be profiled.  Used by trace client to wire the profile-able functions
to tracing.</p>
</dd>
<dt class="field-odd">Return type</dt>
<dd class="field-odd"><p>list</p>
</dd>
</dl>
</dd></dl>

<dl class="py function">
<dt class="sig sig-object py" id="dolon.profiler.profiler">
<span class="sig-prename descclassname"><span class="pre">dolon.profiler.</span></span><span class="sig-name descname"><span class="pre">profiler</span></span><span class="sig-paren">(</span><em class="sig-param"><span class="n"><span class="pre">foo</span></span></em><span class="sig-paren">)</span><a class="headerlink" href="#dolon.profiler.profiler" title="Permalink to this definition">¶</a></dt>
<dd><p>Decorates a callable or coro making it profile-able.</p>
<dl class="field-list simple">
<dt class="field-odd">Parameters</dt>
<dd class="field-odd"><p><strong>foo</strong> (<em>callable</em>) – The callable (sync or async) to profile.</p>
</dd>
</dl>
</dd></dl>

<div class="line-block">
<div class="line"><br /></div>
</div>
</section>
<section id="module-dolon.exceptions">
<span id="exceptions"></span><h1>Exceptions<a class="headerlink" href="#module-dolon.exceptions" title="Permalink to this headline">¶</a></h1>
<p>Dolon exceptions.</p>
<dl class="py exception">
<dt class="sig sig-object py" id="dolon.exceptions.DolonException">
<em class="property"><span class="pre">exception</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.exceptions.</span></span><span class="sig-name descname"><span class="pre">DolonException</span></span><a class="headerlink" href="#dolon.exceptions.DolonException" title="Permalink to this definition">¶</a></dt>
<dd><p>A generic Dolon exception.</p>
</dd></dl>

<dl class="py exception">
<dt class="sig sig-object py" id="dolon.exceptions.InvalidEnvironmentVariable">
<em class="property"><span class="pre">exception</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.exceptions.</span></span><span class="sig-name descname"><span class="pre">InvalidEnvironmentVariable</span></span><a class="headerlink" href="#dolon.exceptions.InvalidEnvironmentVariable" title="Permalink to this definition">¶</a></dt>
<dd><p>Invalid environment variable.</p>
</dd></dl>

<dl class="py exception">
<dt class="sig sig-object py" id="dolon.exceptions.InvalidMessage">
<em class="property"><span class="pre">exception</span> </em><span class="sig-prename descclassname"><span class="pre">dolon.exceptions.</span></span><span class="sig-name descname"><span class="pre">InvalidMessage</span></span><a class="headerlink" href="#dolon.exceptions.InvalidMessage" title="Permalink to this definition">¶</a></dt>
<dd><p>Invalid message.</p>
</dd></dl>

</section>


          </div>
          
        </div>
      </div>
      <div class="sphinxsidebar" role="navigation" aria-label="main navigation">
        <div class="sphinxsidebarwrapper">
<h1 class="logo"><a href="#">dolon</a></h1>








<h3>Navigation</h3>

<div class="relations">
<h3>Related Topics</h3>
<ul>
  <li><a href="#">Documentation overview</a><ul>
  </ul></li>
</ul>
</div>
<div id="searchbox" style="display: none" role="search">
  <h3 id="searchlabel">Quick search</h3>
    <div class="searchformwrapper">
    <form class="search" action="search.html" method="get">
      <input type="text" name="q" aria-labelledby="searchlabel" />
      <input type="submit" value="Go" />
    </form>
    </div>
</div>
<script>$('#searchbox').show(0);</script>








        </div>
      </div>
      <div class="clearer"></div>
    </div>
    <div class="footer">
      &copy;2021, John Pazarzis.
      
      |
      Powered by <a href="http://sphinx-doc.org/">Sphinx 4.0.2</a>
      &amp; <a href="https://github.com/bitprophet/alabaster">Alabaster 0.7.12</a>
      
      |
      <a href="_sources/index.rst.txt"
          rel="nofollow">Page source</a>
    </div>

    

    
  </body>
</html>