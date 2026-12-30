source 'https://rubygems.org'

gem 'fiddle' if Gem.win_platform?

# 本家のlocaleは、コンソールのコードページがUTF-8だと日本語環境でも英語と判定するので、
# Windowsの表示言語を使うように直したものを使う
gem 'locale', github: 'cobodo/locale', branch: 'windows-ui-language' if Gem.win_platform?
