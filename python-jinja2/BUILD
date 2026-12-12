export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 &&

# Flit 4 supports the upstream [project] metadata format
# Limit the local adjustment to the known upstream requirement.
test "$(grep -Fxc 'requires = ["flit_core<4"]' pyproject.toml)" = 1 &&
sed -i 's/^requires = \["flit_core<4"\]$/requires = ["flit_core<5"]/' pyproject.toml &&
grep -Fxq 'requires = ["flit_core<5"]' pyproject.toml &&

wheel_dir=$(mktemp -d "$PWD/.lss-wheel.XXXXXX") &&
stage=$(mktemp -d "$PWD/.lss-stage.XXXXXX") &&
python3 -m build --wheel --no-isolation --outdir "$wheel_dir" &&
test -f "$wheel_dir"/*.whl &&
python3 -m installer --validate-record=all --destdir="$stage" "$wheel_dir"/*.whl &&

test -d "$stage/usr" &&
test -n "$(find "$stage/usr" -type f -path '*/jinja2/__init__.py' -print -quit)" &&
prepare_install &&
cp -rfv --preserve=mode,ownership --remove-destination "$stage"/usr/* /usr/
