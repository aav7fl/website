# Running locally? Try `bundle exec rake` to avoid conflicts with system ruby

require 'fileutils'
require 'html-proofer'
require 'jekyll'
require 'tmpdir'

desc 'Pre-render Mermaid diagrams to static SVGs'
task :mermaid do
  script = File.join('scripts', 'pre-render-mermaid.js')

  unless system('node', '--version', out: File::NULL, err: File::NULL)
    puts 'Node.js not found. Skipping Mermaid pre-render.'.yellow
    next
  end

  # Render when we can. Environments without mermaid-cli, or with a Node too old
  # to run it (some dev containers), fall back to verifying that every diagram
  # already has an up-to-date SVG committed -- which is all a build really needs.
  next if File.exist?(File.join('node_modules', '.bin', 'mmdc')) && system('node', script)

  puts 'Could not pre-render Mermaid diagrams here; checking committed SVGs instead.'.yellow
  next if system('node', script, '--check')

  abort 'Mermaid diagrams are missing or out of date. Render them where mermaid-cli works (`npm ci && npm run mermaid`) and commit the SVGs plus _data/mermaid.json.'.red
end

task :build => :mermaid do
  buildOptions = {
    future: true,
  }

  # Force site into production mode under this step to ensure comments and analytics are enabled.
  ENV['JEKYLL_ENV'] = 'production'

  # Build twice to handle FastImage issue of non-existent images on init build
  puts 'Building site...'.yellow.bold
  orig_stdout = $stdout.clone
  $stdout.reopen('/dev/null', 'w')
  Jekyll::Commands::Build.process(buildOptions)
  $stdout.reopen(orig_stdout)
  Jekyll::Commands::Build.process(buildOptions)
end

task :serve => :mermaid do
  puts 'Serving site...'.yellow.bold

  # `open_url` below asks the OS to open a browser. Inside a dev container that
  # routes through VS Code's CLI shim, which calls the deprecated url.parse()
  # and prints a DEP0169 warning on every start. It is VS Code's code, not ours,
  # so silence just that one code for the processes this task spawns.
  ENV['NODE_OPTIONS'] =
    [ENV['NODE_OPTIONS'], '--disable-warning=DEP0169'].compact.join(' ').strip

  buildOptions = {
    future: true,
    incremental: true,
    watch: true,
    # Lets Build.process start the watcher and return, instead of blocking
    # forever, so the server can be started on this same thread afterwards.
    serving: true,
  }

  serveOptions = {
    host: "0.0.0.0",
    livereload: true,
    livereload_port: 35729,
    open_url: true,
  }

  # Jekyll builds the URL it opens (and logs) from the bind address, giving
  # http://0.0.0.0:3000, which VS Code then opens as 127.0.0.1. Show and open
  # localhost instead -- same server, friendlier URL.
  Jekyll::Commands::Serve.singleton_class.prepend(Module.new do
    def server_address(server, options = {})
      super.sub('://0.0.0.0:', '://localhost:')
    end
  end)

  # Build twice for the same reason :build does: FastImage can only read the
  # dimensions of images that already exist in _site, so the AMP layout gets
  # them on the second pass. Serve.process only starts the web server -- it
  # never builds -- so both passes have to happen here. A _site left over from
  # an earlier run already has the images, so skip the extra ~10s pass then.
  Jekyll::Commands::Build.process(future: true) unless Dir.exist?('_site/assets')
  Jekyll::Commands::Build.process(buildOptions)
  Jekyll::Commands::Serve.process(serveOptions)
end

HTML_PROOFER_EXTERNAL_RETRIES = 3
HTML_PROOFER_RETRY_BASE_DELAY = 5 # seconds; exponential backoff (5s, 10s, 20s)

def html_proofer_options(disable_external:, cache: nil)
  options = {
    allow_hash_href: true,
    disable_external: disable_external,
    ignore_files: [%r{_site/amp/.*}], # Ignore AMP; handled by amphtml-validator
    # Ignore bot-blocking and transient server responses so external checks focus
    # on real link rot (404/410/DNS failures) rather than WAF blocks on CI IPs.
    ignore_status_codes: [
      403, # Forbidden (Cloudflare / WAF bot challenges)
      429, # Too Many Requests (rate limiting)
      502, # Bad Gateway (transient upstream error)
      503, # Service Unavailable (transient upstream error)
      999, # Non-standard anti-bot status (e.g., LinkedIn)
    ],
    ignore_urls: [
      # Internal client-side anchors
      %r{.*/#comment-.*}, # Disqus comments rendered client-side

      # GitHub JS-rendered line and comment anchors
      %r{^https://github\.com/aav7fl/website/blob/72e003eba56facb762a0bd2ffb79876e5a9e299a/\.travis\.yml#L23$},
      %r{^https://github\.com/home-assistant/core/blob/dd7a06b9dca8a04152f6c4ef4828c8e214260393/homeassistant/components/google_assistant/trait\.py#L522-L530$},
      %r{^https://github\.com/Koenkk/zigbee2mqtt/issues/23661#issuecomment-3843098714$},

      # External sites that fail with non-403 crawler/TLS quirks
      %r{^https?://(?:[^/]+\.)?apple\.com(?:/|$)}, # Drops/blocks Typhoeus requests
      %r{^https?://linktr\.ee(?:/|$)}, # Returns 406 to non-browser requests
      %r{^https?://(?:www\.)?loc\.gov(?:/|$)}, # Intermittently breaks/times out
      %r{^https?://(?:www\.)?savaslabs\.com(?:/|$)}, # Blocks CI/Typhoeus requests
      %r{^https?://(?:www\.)?sweetscape\.com(?:/|$)}, # Returns response code 0 with Typhoeus
      %r{^https?://travis-ci\.com(?:/|$)}, # Returns 415 to Typhoeus
      %r{^https?://(?:www\.)?x\.com(?:/|$)}, # Blocks automated requests with non-403 errors
    ],
    swap_urls: {
      %r{^https://www\.kyleniewiada\.org/} => '/', # Check internal links locally before deploy
    },
  }
  options[:cache] = cache if cache
  options
end

def write_html_proofer_report(path, proofer, error)
  return if path.nil? || path.empty?

  lines = if proofer.respond_to?(:failed_checks) && !proofer.failed_checks.empty?
            proofer.failed_checks.map do |failure|
              file_path = failure.respond_to?(:path) ? failure.path : nil
              line_num = failure.respond_to?(:line) ? failure.line : nil
              location = [file_path, line_num].compact.reject { |part| part.to_s.empty? }.join(':')
              desc = failure.respond_to?(:description) ? failure.description : failure.to_s
              location.empty? ? "- #{desc}" : "- `#{location}`: #{desc}"
            end
          else
            [error.message]
          end

  File.write(path, "#{lines.join("\n")}\n")
end

namespace :html_proofer do
  desc 'Check built site internal links, images, and scripts (fast, no network; used on PRs)'
  task :internal do
    puts 'Running html proofer (internal only)...'.yellow.bold
    HTMLProofer.check_directory('_site/', html_proofer_options(disable_external: true)).run
  end

  desc 'Check built site including external links with retries (used by scheduled link check)'
  task :external do
    puts 'Running html proofer (including external links)...'.yellow.bold
    report_path = ENV['HTML_PROOFER_REPORT_FILE']
    FileUtils.rm_f(report_path) if report_path && !report_path.empty?

    # Reuse a temporary cache across retries so URLs that already succeeded are
    # skipped and only failing links are re-fetched.
    Dir.mktmpdir('html-proofer-retry') do |cache_dir|
      options = html_proofer_options(
        disable_external: false,
        cache: {
          timeframe: { external: '1d', internal: '1d' },
          storage_dir: cache_dir,
        },
      )

      attempts = 0
      begin
        attempts += 1
        proofer = HTMLProofer.check_directory('_site/', options)
        proofer.run
      rescue StandardError => e
        # Only retry HTMLProofer check failures, not configuration or runtime crashes.
        raise unless e.message.include?('HTML-Proofer found')

        if attempts > HTML_PROOFER_EXTERNAL_RETRIES
          write_html_proofer_report(report_path, proofer, e)
          raise
        end

        delay = HTML_PROOFER_RETRY_BASE_DELAY * (2**(attempts - 1))
        puts "External link check failed (attempt #{attempts}/#{HTML_PROOFER_EXTERNAL_RETRIES + 1}); retrying failed links in #{delay}s...".yellow
        sleep(delay)
        retry
      end
    end
  end
end

desc 'Test built site with html_proofer (internal only; run html_proofer:external for external links)'
task :html_proofer => 'html_proofer:internal'

task :clean do
  puts 'Cleaning up _site...'.yellow.bold
  Jekyll::Commands::Clean.process({})
end

task :default => [:serve]

# Lives outside the workspace: Jekyll's file watcher walks every directory in
# the repo (its excludes only filter events), and torch's ~2,500 directories
# over the bind mount added ~45s to every `rake serve` start.
BIRDS_PYTHON = '/opt/venv-birds/bin/python'

def run_birds_script(script, *default_args, forward_extra: true)
  extra_args = if forward_extra
                 args = ARGV.drop_while { |arg| arg != '--' }.drop(1)
                 args.each { |arg| task(arg.to_sym) {} unless Rake::Task.task_defined?(arg) }
                 args
               else
                 []
               end
  sh(BIRDS_PYTHON, "scripts/birds/#{script}", *default_args, *extra_args) do |ok, status|
    next if ok

    if status&.signaled?
      sig = status.termsig
      name = Signal.signame(sig) || sig.to_s
      exit(128 + sig) if name == 'INT'
      hint = if name == 'KILL'
               ' (usually out of memory in the container; check `ps aux` for a leftover python process or restart the container)'
             else
               ''
             end
      abort "scripts/birds/#{script} was killed by signal #{sig} (SIG#{name})#{hint}"
    end
    exit(status&.exitstatus || 1)
  end
end

namespace :birds do
  desc "Set up offline data: eBird codes, ABA checklist, the pinned AI model and its embeddings (safe to re-run)"
  task :setup do
    run_birds_script('setup_offline_assets.py')
  end

  # Options after "--" go to the migration, e.g. -- --yes
  desc "After an eBird taxonomy update: rebuild taxonomy_sibley.csv, migrate the catalog to it (renames, splits), rebuild embeddings"
  task :update_taxonomy do
    run_birds_script('setup_offline_assets.py', '--refresh-taxonomy', '--skip-models', forward_extra: false)
    run_birds_script('migrate_taxonomy.py')
    run_birds_script('setup_offline_assets.py', forward_extra: false)
  end

  desc "Update _data/birds.yml to the current taxonomy_sibley.csv (options after --, e.g. -- --check or -- --yes)"
  task :migrate_taxonomy do
    run_birds_script('migrate_taxonomy.py')
  end

  desc "Import photos from _staging/ into assets/img/birds/ and _data/birds.yml (options after --, e.g. -- --americas)"
  task :import do
    run_birds_script('import_birds.py')
  end

  desc "Report (or, with -- --apply, remove) old bird photo versions from git history. Rewrites history!"
  task :compact_history do
    run_birds_script('compact_history.py')
  end

  desc "Run auto-ingestion for high-confidence AI matches (>90%)"
  task :auto do
    run_birds_script('import_birds.py', '--auto')
  end

  desc "Update the bird pipeline's Python packages now (only switches if the new versions pass the checks)"
  task :update_deps do
    run_birds_script('update_deps.py')
  end

  desc "Check every bird pipeline dependency and explain how to fix anything broken"
  task :doctor do
    run_birds_script('doctor.py')
  end

  desc "Run the bird pipeline's unit test suite"
  task :test do
    sh BIRDS_PYTHON, '-m', 'unittest', 'discover', '-s', 'scripts/birds', '-p', 'test_*.py', '-v'
  end

  desc "Measure the AI model's accuracy on the catalog photos (try a candidate with -- --model-dir DIR)"
  task :evaluate do
    run_birds_script('evaluate_model.py')
  end

  desc "Write copyright tags into every already-imported bird photo"
  task :copyright do
    run_birds_script('import_birds.py', '--stamp-copyright')
  end

  desc "Force re-import of all photos in _staging/"
  task :reimport do
    run_birds_script('import_birds.py', '--force')
  end
end
