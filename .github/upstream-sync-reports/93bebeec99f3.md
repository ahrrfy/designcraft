# Upstream integration review

CONFLICTS: automatic merge stopped safely to preserve Smart Design features. Resolve conflicts manually.

- Fork main base: 78b4c8d0b0f647bb7339b7e40e8deadbd44879fa
- Upstream main: 93bebeec99f3e353a6ca7c77bd6f52533ea451ae
- Source: https://github.com/storytold/designcraft

## Conflicting paths

~~~text
.github/workflows/release.yml
.gitignore
ASSETS.md
Cargo.lock
Cargo.toml
README.md
ROADMAP.md
apps/designcraft/Cargo.toml
apps/designcraft/build.rs
apps/designcraft/src/control_server.rs
apps/designcraft/src/main.rs
apps/designcraft/src/profile.rs
contributors/people.toml
crates/color/src/gradient.rs
crates/compose/src/cache.rs
crates/compose/src/shape.rs
crates/compose/src/tests.rs
crates/compose/src/warichu.rs
crates/doc/src/build.rs
crates/doc/src/edit.rs
crates/doc/src/lib.rs
crates/doc/src/tests.rs
crates/engine/Cargo.toml
crates/engine/src/cmd/book.rs
crates/engine/src/cmd/captions.rs
crates/engine/src/cmd/export.rs
crates/engine/src/cmd/export/pdf.rs
crates/engine/src/cmd/file/new.rs
crates/engine/src/cmd/file/place.rs
crates/engine/src/cmd/file/registry.rs
crates/engine/src/cmd/file/save.rs
crates/engine/src/cmd/fonts.rs
crates/engine/src/cmd/interchange.rs
crates/engine/src/cmd/layout/registry.rs
crates/engine/src/cmd/layout/sections.rs
crates/engine/src/cmd/links.rs
crates/engine/src/cmd/liquid.rs
crates/engine/src/cmd/object.rs
crates/engine/src/cmd/package.rs
crates/engine/src/cmd/print.rs
crates/engine/src/cmd/style.rs
crates/engine/src/cmd/style/object.rs
crates/engine/src/cmd/toc.rs
crates/engine/src/cmd/variables/tests.rs
crates/engine/src/dtd.rs
crates/engine/src/guard.rs
crates/engine/src/io.rs
crates/engine/src/lib.rs
crates/engine/src/tests.rs
crates/engine/src/tests/file_guard.rs
crates/engine/src/tooling.rs
crates/fonts/src/fontdb/scoped.rs
crates/fonts/src/fontdb/tests/fallback.rs
crates/fonts/src/lib.rs
crates/format/src/lib.rs
crates/format/src/tests.rs
crates/idml/src/export/designmap.rs
crates/idml/src/export/story.rs
crates/idml/src/lib.rs
crates/images/Cargo.toml
crates/images/src/lib.rs
crates/images/src/tests.rs
crates/mcp/src/backend.rs
crates/mcp/src/server.rs
crates/mcp/src/tests.rs
crates/mcp/src/tools.rs
crates/pdf/Cargo.toml
crates/pdf/src/export/pipeline.rs
crates/pdf/src/lib.rs
crates/pdf/src/text.rs
crates/render/Cargo.toml
crates/render/src/draw.rs
crates/render/src/fx.rs
crates/render/src/images.rs
crates/render/src/lib.rs
crates/render/src/tests.rs
crates/textimport/src/xlsx.rs
crates/ui-egui/Cargo.toml
crates/ui-egui/src/about.rs
crates/ui-egui/src/app.rs
crates/ui-egui/src/app/file_dialogs.rs
crates/ui-egui/src/app/files.rs
crates/ui-egui/src/app/frame.rs
crates/ui-egui/src/chrome/app_bar.rs
crates/ui-egui/src/chrome/start_screen.rs
crates/ui-egui/src/chrome/status_bar.rs
crates/ui-egui/src/chrome/tests.rs
crates/ui-egui/src/control.rs
crates/ui-egui/src/credits.rs
crates/ui-egui/src/dialogs.rs
crates/ui-egui/src/effects_dialog.rs
crates/ui-egui/src/lib.rs
crates/ui-egui/src/menus/quick_apply.rs
crates/ui-egui/src/menus/tests.rs
crates/ui-egui/src/panels/conditions.rs
crates/ui-egui/src/panels/datamerge.rs
crates/ui-egui/src/panels/layers.rs
crates/ui-egui/src/panels/notes.rs
crates/ui-egui/src/panels/pages.rs
crates/ui-egui/src/panels/properties/flex.rs
crates/ui-egui/src/panels/properties/text.rs
crates/ui-egui/src/panels/swatches.rs
crates/ui-egui/src/services.rs
crates/ui-egui/src/story_editor.rs
crates/ui-egui/src/theme.rs
crates/ui-egui/src/toolbar.rs
crates/ui-egui/src/widgets.rs
docs/gaps.md
docs/roadmap.md
packaging/windows/package.ps1
~~~

## Upstream changed paths

~~~text
M	.cargo/config.toml
A	.github/nightly-linux-signing-key.asc
A	.github/nightly-signing-policy.json
A	.github/workflows/house-rules.yml
A	.github/workflows/nightly-dispatch.yml
A	.github/workflows/nightly-sign.yml
A	.github/workflows/nightly.yml
A	.github/workflows/notify-services.yml
M	.github/workflows/packaging-lint.yml
M	.github/workflows/release.yml
M	.github/workflows/sonarcloud.yml
M	.gitignore
M	AGENTS.md
M	ASSETS.md
M	CLAUDE.md
M	Cargo.lock
M	Cargo.toml
M	NOTICE
M	README.md
M	ROADMAP.md
M	apps/designcraft-cli/Cargo.toml
M	apps/designcraft-cli/examples/pdf_export.rs
M	apps/designcraft-cli/src/main.rs
M	apps/designcraft-cli/src/perf.rs
M	apps/designcraft-cli/src/stress.rs
A	apps/designcraft-cli/tests/it/args.rs
M	apps/designcraft-cli/tests/it/cli.rs
M	apps/designcraft-cli/tests/it/main.rs
M	apps/designcraft-web/Cargo.toml
M	apps/designcraft-web/src/browser_policy.rs
M	apps/designcraft-web/src/main.rs
A	apps/designcraft-web/src/prefs_store.rs
M	apps/designcraft-web/src/web.rs
M	apps/designcraft/Cargo.toml
M	apps/designcraft/build.rs
A	apps/designcraft/src/build_channel.rs
A	apps/designcraft/src/build_flavor.rs
A	apps/designcraft/src/clipboard_image.rs
M	apps/designcraft/src/control_server.rs
M	apps/designcraft/src/gpu.rs
M	apps/designcraft/src/gpu/backend.rs
M	apps/designcraft/src/gpu_limits.rs
A	apps/designcraft/src/launch_profile.rs
M	apps/designcraft/src/logging.rs
M	apps/designcraft/src/main.rs
M	apps/designcraft/src/native_menu.rs
A	apps/designcraft/src/nightly_session.rs
A	apps/designcraft/src/pointer.rs
A	apps/designcraft/src/process_identity.rs
M	apps/designcraft/src/profile.rs
A	apps/designcraft/src/window_frame.rs
M	assets/app-icon/README.md
A	assets/app-icon/designcraft-nightly-1024.png
A	assets/app-icon/designcraft-nightly.icns
A	assets/app-icon/designcraft-nightly.ico
A	assets/app-icon/designcraft-nightly.png
A	assets/app-icon/nightly-provenance.json
M	contributors/people.toml
A	craft-i18n.rev
M	crates/color/Cargo.toml
M	crates/color/src/cms.rs
M	crates/color/src/cms/icc.rs
M	crates/color/src/cms/lab.rs
M	crates/color/src/cms/tests.rs
M	crates/color/src/gradient.rs
M	crates/color/src/lib.rs
M	crates/compose/Cargo.toml
M	crates/compose/src/bidi.rs
M	crates/compose/src/breaker.rs
M	crates/compose/src/cache.rs
M	crates/compose/src/grep.rs
M	crates/compose/src/hyphen.rs
M	crates/compose/src/hyphen/dict.rs
M	crates/compose/src/kenten.rs
M	crates/compose/src/lib.rs
M	crates/compose/src/mojikumi.rs
M	crates/compose/src/notes.rs
M	crates/compose/src/optical.rs
M	crates/compose/src/outline.rs
M	crates/compose/src/overlay.rs
M	crates/compose/src/parabox.rs
M	crates/compose/src/placed.rs
A	crates/compose/src/reuse.rs
M	crates/compose/src/ruby.rs
M	crates/compose/src/shape.rs
M	crates/compose/src/table.rs
M	crates/compose/src/table/border_tests.rs
M	crates/compose/src/tests.rs
M	crates/compose/src/vars.rs
M	crates/compose/src/warichu.rs
M	crates/compose/src/wrap.rs
M	crates/compose/src/xref.rs
A	crates/compose/tests/autocraft_regression_2486.rs
A	crates/compose/tests/it/initial_font_catalog.rs
A	crates/compose/tests/it/main.rs
M	crates/doc/src/anchored.rs
M	crates/doc/src/arrow.rs
A	crates/doc/src/asset_data.rs
A	crates/doc/src/asset_data/store.rs
M	crates/doc/src/assets.rs
M	crates/doc/src/attrs/char_attrs.rs
M	crates/doc/src/attrs/language.rs
M	crates/doc/src/attrs/para_attrs.rs
M	crates/doc/src/attrs/tests.rs
M	crates/doc/src/build.rs
M	crates/doc/src/datamerge.rs
M	crates/doc/src/edit.rs
M	crates/doc/src/endnotes.rs
M	crates/doc/src/flex.rs
A	crates/doc/src/generated.rs
M	crates/doc/src/item.rs
M	crates/doc/src/item/effects.rs
M	crates/doc/src/item/graphic.rs
M	crates/doc/src/item/paint.rs
M	crates/doc/src/item/text_frame.rs
A	crates/doc/src/items.rs
M	crates/doc/src/lib.rs
M	crates/doc/src/mojikumi.rs
M	crates/doc/src/notes.rs
A	crates/doc/src/numbering.rs
M	crates/doc/src/page.rs
M	crates/doc/src/ruby.rs
M	crates/doc/src/selection.rs
M	crates/doc/src/slice.rs
A	crates/doc/src/stories.rs
M	crates/doc/src/story.rs
M	crates/doc/src/styles.rs
M	crates/doc/src/swatch_refs.rs
M	crates/doc/src/table.rs
M	crates/doc/src/table/cell.rs
M	crates/doc/src/table/edit.rs
M	crates/doc/src/table/merge.rs
M	crates/doc/src/tests.rs
M	crates/doc/src/vars.rs
M	crates/doc/src/xref.rs
A	crates/doc/tests/autocraft_regression.rs
A	crates/doc/tests/autocraft_regression_2514.rs
A	crates/doc/tests/graphic_layer_choice.rs
M	crates/engine/Cargo.toml
A	crates/engine/src/asset_io.rs
M	crates/engine/src/autosize.rs
M	crates/engine/src/cmd.rs
A	crates/engine/src/cmd/alpha_wrap.rs
M	crates/engine/src/cmd/anchored.rs
M	crates/engine/src/cmd/anchors.rs
M	crates/engine/src/cmd/book.rs
M	crates/engine/src/cmd/book/safety_tests.rs
M	crates/engine/src/cmd/buttons.rs
M	crates/engine/src/cmd/captions.rs
M	crates/engine/src/cmd/changes.rs
M	crates/engine/src/cmd/color_theme.rs
M	crates/engine/src/cmd/datamerge.rs
M	crates/engine/src/cmd/datamerge/fill.rs
M	crates/engine/src/cmd/datamerge/parse.rs
M	crates/engine/src/cmd/datamerge/tests.rs
M	crates/engine/src/cmd/edit.rs
A	crates/engine/src/cmd/edit/object_cut_clipboard_tests.rs
M	crates/engine/src/cmd/edit/text_clipboard_tests.rs
M	crates/engine/src/cmd/editorial.rs
M	crates/engine/src/cmd/endnotes.rs
M	crates/engine/src/cmd/export.rs
M	crates/engine/src/cmd/export/flatten.rs
M	crates/engine/src/cmd/export/formats.rs
A	crates/engine/src/cmd/export/linked_tests.rs
M	crates/engine/src/cmd/export/pdf.rs
M	crates/engine/src/cmd/export/registry.rs
M	crates/engine/src/cmd/export/text_tests.rs
A	crates/engine/src/cmd/export_batch.rs
M	crates/engine/src/cmd/file.rs
M	crates/engine/src/cmd/file/bytes.rs
M	crates/engine/src/cmd/file/eps_place_tests.rs
M	crates/engine/src/cmd/file/new.rs
M	crates/engine/src/cmd/file/open.rs
M	crates/engine/src/cmd/file/place.rs
M	crates/engine/src/cmd/file/registry.rs
M	crates/engine/src/cmd/file/save.rs
A	crates/engine/src/cmd/file/save_format_tests.rs
M	crates/engine/src/cmd/file/snippets.rs
M	crates/engine/src/cmd/find.rs
M	crates/engine/src/cmd/find/tests.rs
M	crates/engine/src/cmd/flex.rs
M	crates/engine/src/cmd/fonts.rs
M	crates/engine/src/cmd/guides.rs
M	crates/engine/src/cmd/index.rs
M	crates/engine/src/cmd/interactive.rs
M	crates/engine/src/cmd/interchange.rs
M	crates/engine/src/cmd/layout.rs
M	crates/engine/src/cmd/layout/layers.rs
M	crates/engine/src/cmd/layout/margins.rs
M	crates/engine/src/cmd/layout/pages.rs
M	crates/engine/src/cmd/layout/parents.rs
M	crates/engine/src/cmd/layout/registry.rs
M	crates/engine/src/cmd/layout/sections.rs
M	crates/engine/src/cmd/linked.rs
M	crates/engine/src/cmd/links.rs
M	crates/engine/src/cmd/links/tests.rs
M	crates/engine/src/cmd/liquid.rs
M	crates/engine/src/cmd/load_styles.rs
M	crates/engine/src/cmd/load_styles/tests.rs
M	crates/engine/src/cmd/mathexpr.rs
M	crates/engine/src/cmd/media.rs
A	crates/engine/src/cmd/native_links.rs
A	crates/engine/src/cmd/native_links/tests.rs
M	crates/engine/src/cmd/notes.rs
M	crates/engine/src/cmd/object.rs
M	crates/engine/src/cmd/overrides.rs
M	crates/engine/src/cmd/package.rs
M	crates/engine/src/cmd/package/tests.rs
A	crates/engine/src/cmd/parent_resize_tests.rs
A	crates/engine/src/cmd/paste_image.rs
M	crates/engine/src/cmd/paste_svg.rs
M	crates/engine/src/cmd/paths.rs
M	crates/engine/src/cmd/pdflayers.rs
M	crates/engine/src/cmd/pdflayers/tests.rs
M	crates/engine/src/cmd/place_text.rs
M	crates/engine/src/cmd/place_text/tests.rs
M	crates/engine/src/cmd/preflight.rs
A	crates/engine/src/cmd/preflight/ink_limit.rs
A	crates/engine/src/cmd/preflight/white_overprint.rs
A	crates/engine/src/cmd/preflight/white_overprint/tests.rs
M	crates/engine/src/cmd/prefs.rs
M	crates/engine/src/cmd/prepress.rs
M	crates/engine/src/cmd/print.rs
M	crates/engine/src/cmd/scripts.rs
M	crates/engine/src/cmd/select.rs
M	crates/engine/src/cmd/spelling.rs
M	crates/engine/src/cmd/strokes.rs
M	crates/engine/src/cmd/style.rs
M	crates/engine/src/cmd/style/color.rs
M	crates/engine/src/cmd/style/object.rs
M	crates/engine/src/cmd/style/paragraph.rs
M	crates/engine/src/cmd/style/swatches.rs
M	crates/engine/src/cmd/table.rs
M	crates/engine/src/cmd/table/cell.rs
M	crates/engine/src/cmd/table/content.rs
M	crates/engine/src/cmd/table/options.rs
M	crates/engine/src/cmd/table/registry.rs
M	crates/engine/src/cmd/table/selection.rs
M	crates/engine/src/cmd/table/structure.rs
M	crates/engine/src/cmd/table/styles.rs
M	crates/engine/src/cmd/table/target.rs
M	crates/engine/src/cmd/text.rs
M	crates/engine/src/cmd/text/asian.rs
M	crates/engine/src/cmd/text/caret.rs
M	crates/engine/src/cmd/text/edit.rs
M	crates/engine/src/cmd/text/format.rs
M	crates/engine/src/cmd/text/story.rs
A	crates/engine/src/cmd/text/target_tests.rs
M	crates/engine/src/cmd/toc.rs
M	crates/engine/src/cmd/variables.rs
M	crates/engine/src/cmd/variables/tests.rs
M	crates/engine/src/cmd/xml.rs
M	crates/engine/src/cmd/xref.rs
A	crates/engine/src/disk_version.rs
M	crates/engine/src/dtd.rs
M	crates/engine/src/file_access.rs
M	crates/engine/src/guard.rs
M	crates/engine/src/io.rs
M	crates/engine/src/lib.rs
M	crates/engine/src/math.rs
M	crates/engine/src/math/tests.rs
A	crates/engine/src/profile.rs
M	crates/engine/src/recovery.rs
M	crates/engine/src/recovery/tests.rs
M	crates/engine/src/sample.rs
M	crates/engine/src/script.rs
M	crates/engine/src/separations.rs
M	crates/engine/src/tests.rs
M	crates/engine/src/tests/autosize.rs
M	crates/engine/src/tests/file_guard.rs
M	crates/engine/src/tests/idml.rs
M	crates/engine/src/tests/ime.rs
M	crates/engine/src/tests/linked_paths.rs
M	crates/engine/src/tests/roots.rs
M	crates/engine/src/tests/table.rs
M	crates/engine/src/tooling.rs
A	crates/engine/tests/autocraft_regression_2416.rs
A	crates/engine/tests/autocraft_regression_2422.rs
A	crates/engine/tests/autocraft_regression_2596.rs
A	crates/engine/tests/hyperlink_offsets.rs
A	crates/engine/tests/it/caret_line_end.rs
M	crates/engine/tests/it/combined_close_glyph.rs
A	crates/engine/tests/it/find_footnotes.rs
A	crates/engine/tests/it/insert_pages_parent.rs
A	crates/engine/tests/it/layer_delete_unused.rs
A	crates/engine/tests/it/layer_merge_descendants.rs
M	crates/engine/tests/it/main.rs
A	crates/engine/tests/it/pdf_flatten_print_regressions.rs
A	crates/engine/tests/it/save_conflict.rs
A	crates/engine/tests/it/save_readability.rs
M	crates/engine/tests/it/stroke_tint_range.rs
A	crates/engine/tests/it/text_frame_options_enabled.rs
A	crates/engine/tests/native_page_link_collision.rs
M	crates/engine/tests/pdf_optional_content.rs
A	crates/engine/tests/primary_reflow.rs
A	crates/engine/tests/revision_load.rs
M	crates/engine/tests/support/optional_content.rs
M	crates/engine/tests/support/optional_content_xref.rs
M	crates/epub/Cargo.toml
M	crates/epub/src/chapters.rs
M	crates/epub/src/css.rs
M	crates/epub/src/html.rs
M	crates/epub/src/lib.rs
M	crates/epub/src/package.rs
M	crates/epub/src/story_writer.rs
M	crates/epub/src/tests.rs
M	crates/epub/tests/it/grouped_reading_order.rs
M	crates/fonts/src/fontdb.rs
M	crates/fonts/src/fontdb/db.rs
M	crates/fonts/src/fontdb/face.rs
M	crates/fonts/src/fontdb/fallback.rs
M	crates/fonts/src/fontdb/names.rs
M	crates/fonts/src/fontdb/outline.rs
M	crates/fonts/src/fontdb/scoped.rs
M	crates/fonts/src/fontdb/system.rs
M	crates/fonts/src/fontdb/tests.rs
M	crates/fonts/src/fontdb/tests/docfonts.rs
M	crates/fonts/src/fontdb/tests/fallback.rs
M	crates/fonts/src/fontdb/tests/sysfonts.rs
M	crates/fonts/src/lib.rs
A	crates/fonts/src/psname.rs
M	crates/fonts/src/testing.rs
M	crates/fonts/src/vertical.rs
M	crates/format/Cargo.toml
M	crates/format/src/lib.rs
M	crates/format/src/tests.rs
M	crates/geom/src/corners.rs
M	crates/geom/src/freehand.rs
M	crates/geom/src/hit.rs
M	crates/geom/src/lib.rs
A	crates/geom/src/offset.rs
M	crates/geom/src/path.rs
M	crates/geom/src/pathfinder.rs
M	crates/geom/src/stroke_style.rs
M	crates/geom/src/trace.rs
M	crates/geom/src/units.rs
M	crates/geom/src/warp.rs
M	crates/idml/Cargo.toml
M	crates/idml/src/export.rs
M	crates/idml/src/export/common.rs
M	crates/idml/src/export/designmap.rs
M	crates/idml/src/export/fonts_prefs.rs
M	crates/idml/src/export/graphics.rs
M	crates/idml/src/export/item.rs
M	crates/idml/src/export/spread.rs
M	crates/idml/src/export/story.rs
M	crates/idml/src/export/styles.rs
M	crates/idml/src/export/table.rs
M	crates/idml/src/export/text_attrs.rs
M	crates/idml/src/import.rs
M	crates/idml/src/import/document.rs
M	crates/idml/src/import/frame.rs
M	crates/idml/src/import/item.rs
A	crates/idml/src/import/nesting.rs
M	crates/idml/src/import/object_style.rs
M	crates/idml/src/import/package.rs
M	crates/idml/src/import/spread.rs
M	crates/idml/src/import/story.rs
M	crates/idml/src/import/styles.rs
M	crates/idml/src/import/swatches.rs
M	crates/idml/src/import/table.rs
M	crates/idml/src/import/text_attrs.rs
M	crates/idml/src/import/values.rs
M	crates/idml/src/lib.rs
M	crates/idml/src/names.rs
M	crates/idml/src/ruby.rs
M	crates/idml/src/tests.rs
M	crates/idml/src/tests/assets.rs
A	crates/idml/src/tests/hostile.rs
M	crates/idml/src/tests/object_styles.rs
A	crates/idml/src/tests/override_pairs.rs
M	crates/idml/src/tests/wrap.rs
M	crates/idml/src/xml.rs
A	crates/idml/tests/autocraft_regression_2410.rs
M	crates/images/Cargo.toml
M	crates/images/src/colour.rs
M	crates/images/src/colour/tests.rs
M	crates/images/src/eps.rs
M	crates/images/src/jpeg.rs
M	crates/images/src/lib.rs
M	crates/images/src/psd.rs
A	crates/images/src/resolution.rs
M	crates/images/src/tests.rs
A	crates/images/src/tiff_reduced.rs
M	crates/images/src/tone.rs
A	crates/images/src/wmf.rs
M	crates/mcp/Cargo.toml
A	crates/mcp/src/agents.rs
M	crates/mcp/src/backend.rs
M	crates/mcp/src/headless.rs
M	crates/mcp/src/lib.rs
M	crates/mcp/src/server.rs
M	crates/mcp/src/tests.rs
M	crates/mcp/src/tools.rs
A	crates/mcp/tests/it/agents.rs
M	crates/mcp/tests/it/main.rs
A	crates/mcp/tests/it/open_book.rs
M	crates/pdf/Cargo.toml
A	crates/pdf/src/default_cmyk.rs
M	crates/pdf/src/export.rs
M	crates/pdf/src/export/booklet.rs
M	crates/pdf/src/export/common.rs
M	crates/pdf/src/export/graphics.rs
M	crates/pdf/src/export/images.rs
M	crates/pdf/src/export/paint.rs
M	crates/pdf/src/export/pipeline.rs
M	crates/pdf/src/export/walk.rs
M	crates/pdf/src/forms.rs
M	crates/pdf/src/gradient_inks.rs
M	crates/pdf/src/lib.rs
M	crates/pdf/src/links.rs
M	crates/pdf/src/optional_content.rs
M	crates/pdf/src/pdfx.rs
M	crates/pdf/src/pdfx/fonts.rs
M	crates/pdf/src/pdfx/fonts/tests.rs
M	crates/pdf/src/pdfx/tests.rs
M	crates/pdf/src/pdfx1a.rs
M	crates/pdf/src/print_tests.rs
M	crates/pdf/src/registration_tests.rs
M	crates/pdf/src/rtl_tests.rs
A	crates/pdf/src/svg_options.rs
M	crates/pdf/src/tests.rs
M	crates/pdf/src/text.rs
M	crates/pdf/src/transitions.rs
M	crates/pdf/src/x1a_tests.rs
A	crates/pdf/tests/autocraft_regression.rs
M	crates/pdf/tests/it/gradient_color_spaces.rs
M	crates/pdf/tests/it/page_entry_search_contract.rs
M	crates/pdf/tests/it/spot_gradients.rs
M	crates/pdf/tests/support/image_content_cache_contract.rs
M	crates/pdf/tests/support/image_fixtures.rs
M	crates/pptx/Cargo.toml
M	crates/pptx/src/fonts.rs
M	crates/pptx/src/lib.rs
A	crates/pptx/src/model.rs
D	crates/pptx/src/package.rs
M	crates/pptx/src/slide.rs
M	crates/pptx/src/table.rs
M	crates/pptx/src/tests.rs
M	crates/pptx/src/text.rs
D	crates/pptx/src/xml.rs
M	crates/render/Cargo.toml
M	crates/render/src/blendspace.rs
M	crates/render/src/color.rs
M	crates/render/src/colorize.rs
M	crates/render/src/damage.rs
M	crates/render/src/decode.rs
M	crates/render/src/draw.rs
M	crates/render/src/driver.rs
M	crates/render/src/fx.rs
M	crates/render/src/images.rs
M	crates/render/src/lib.rs
M	crates/render/src/pdf_layers.rs
M	crates/render/src/pdf_raster.rs
A	crates/render/src/prepare.rs
A	crates/render/src/proxy.rs
M	crates/render/src/stroke.rs
M	crates/render/src/tests.rs
M	crates/render/src/text.rs
M	crates/render/src/types.rs
M	crates/render/tests/it/colorize.rs
M	crates/render/tests/it/effects.rs
A	crates/render/tests/it/initial_font_catalog.rs
M	crates/render/tests/it/main.rs
M	crates/render/tests/it/placed_pdf.rs
M	crates/textimport/Cargo.toml
M	crates/textimport/src/docx.rs
M	crates/textimport/src/docx/tests.rs
D	crates/textimport/src/docx_numbering.rs
M	crates/textimport/src/export.rs
M	crates/textimport/src/lib.rs
M	crates/textimport/src/rtf.rs
M	crates/textimport/src/tagged.rs
M	crates/textimport/src/xlsx.rs
A	crates/textimport/tests/autocraft_regression_2584.rs
A	crates/tools/src/anchored.rs
M	crates/tools/src/layout.rs
M	crates/tools/src/lib.rs
M	crates/tools/src/nav.rs
M	crates/tools/src/pen.rs
M	crates/tools/src/select.rs
M	crates/tools/src/snap.rs
M	crates/tools/src/snap/tests.rs
M	crates/tools/src/tests.rs
M	crates/tools/src/text.rs
M	crates/tools/src/xform.rs
A	crates/tools/tests/autocraft_regression_2542.rs
M	crates/ui-egui/Cargo.toml
M	crates/ui-egui/build.rs
A	crates/ui-egui/examples/transform_shot.rs
M	crates/ui-egui/examples/ui_shot.rs
M	crates/ui-egui/src/about.rs
A	crates/ui-egui/src/agents.rs
M	crates/ui-egui/src/app.rs
M	crates/ui-egui/src/app/clipboard.rs
M	crates/ui-egui/src/app/commands.rs
M	crates/ui-egui/src/app/control.rs
M	crates/ui-egui/src/app/file_dialogs.rs
M	crates/ui-egui/src/app/files.rs
M	crates/ui-egui/src/app/frame.rs
M	crates/ui-egui/src/app/ime.rs
M	crates/ui-egui/src/app/input.rs
A	crates/ui-egui/src/app/opening.rs
M	crates/ui-egui/src/app/quit.rs
M	crates/ui-egui/src/app/screenshot.rs
M	crates/ui-egui/src/app/view.rs
M	crates/ui-egui/src/canvas.rs
A	crates/ui-egui/src/canvas/caret.rs
M	crates/ui-egui/src/canvas/column_guides.rs
M	crates/ui-egui/src/canvas/frames.rs
M	crates/ui-egui/src/canvas/guides.rs
M	crates/ui-egui/src/canvas/ime.rs
M	crates/ui-egui/src/canvas/input.rs
M	crates/ui-egui/src/canvas/page_decor.rs
A	crates/ui-egui/src/canvas/place_cursor.rs
M	crates/ui-egui/src/canvas/render.rs
M	crates/ui-egui/src/canvas/rulers.rs
M	crates/ui-egui/src/canvas/scroll.rs
A	crates/ui-egui/src/canvas/successor_tests.rs
M	crates/ui-egui/src/canvas/tests.rs
M	crates/ui-egui/src/canvas/text_overlay.rs
M	crates/ui-egui/src/canvas/tool_overlays.rs
M	crates/ui-egui/src/canvas/view.rs
A	crates/ui-egui/src/channel.rs
M	crates/ui-egui/src/chrome.rs
M	crates/ui-egui/src/chrome/app_bar.rs
M	crates/ui-egui/src/chrome/control_bar.rs
M	crates/ui-egui/src/chrome/start_screen.rs
M	crates/ui-egui/src/chrome/status_bar.rs
A	crates/ui-egui/src/chrome/successor_tests.rs
M	crates/ui-egui/src/chrome/tests.rs
M	crates/ui-egui/src/control.rs
M	crates/ui-egui/src/credits.rs
A	crates/ui-egui/src/credits/successor_tests.rs
M	crates/ui-egui/src/cursors.rs
M	crates/ui-egui/src/dialogs.rs
A	crates/ui-egui/src/dialogs/cell_options_form.rs
A	crates/ui-egui/src/dialogs/char_sections.rs
A	crates/ui-egui/src/dialogs/cjk_forms.rs
A	crates/ui-egui/src/dialogs/color_forms.rs
A	crates/ui-egui/src/dialogs/command_form.rs
A	crates/ui-egui/src/dialogs/document_forms.rs
A	crates/ui-egui/src/dialogs/export_forms.rs
A	crates/ui-egui/src/dialogs/find_forms.rs
A	crates/ui-egui/src/dialogs/frame_forms.rs
A	crates/ui-egui/src/dialogs/framework.rs
A	crates/ui-egui/src/dialogs/import_forms.rs
A	crates/ui-egui/src/dialogs/layout_forms.rs
M	crates/ui-egui/src/dialogs/options.rs
A	crates/ui-egui/src/dialogs/paragraph_forms.rs
A	crates/ui-egui/src/dialogs/preferences.rs
A	crates/ui-egui/src/dialogs/simple_forms.rs
A	crates/ui-egui/src/dialogs/special_forms.rs
M	crates/ui-egui/src/dialogs/style_cjk.rs
A	crates/ui-egui/src/dialogs/style_forms.rs
A	crates/ui-egui/src/dialogs/successor_dialog_tests.rs
A	crates/ui-egui/src/dialogs/successor_find_tests.rs
A	crates/ui-egui/src/dialogs/successor_pending_tests.rs
A	crates/ui-egui/src/dialogs/successor_tests.rs
A	crates/ui-egui/src/dialogs/tab_forms.rs
A	crates/ui-egui/src/dialogs/table_forms.rs
A	crates/ui-egui/src/dialogs/table_layout_kit.rs
M	crates/ui-egui/src/dialogs/tests.rs
A	crates/ui-egui/src/dialogs/text_forms.rs
M	crates/ui-egui/src/dock.rs
M	crates/ui-egui/src/effects_dialog.rs
A	crates/ui-egui/src/effects_dialog/successor_tests.rs
A	crates/ui-egui/src/export_batch_dialog.rs
A	crates/ui-egui/src/framework_host.rs
A	crates/ui-egui/src/framework_keys_tests.rs
A	crates/ui-egui/src/framework_opacity.rs
A	crates/ui-egui/src/framework_opacity_tests.rs
A	crates/ui-egui/src/framework_review_numeric_owner_tests.rs
A	crates/ui-egui/src/framework_tab_diagnostic_tests.rs
A	crates/ui-egui/src/framework_tab_sdk_tests.rs
A	crates/ui-egui/src/framework_transform.rs
A	crates/ui-egui/src/framework_transform_tests.rs
M	crates/ui-egui/src/guide_selection_tests.rs
M	crates/ui-egui/src/i18n.rs
M	crates/ui-egui/src/i18n/ar.rs
M	crates/ui-egui/src/i18n/cs.rs
M	crates/ui-egui/src/i18n/de.rs
M	crates/ui-egui/src/i18n/fr.rs
A	crates/ui-egui/src/i18n/hu.rs
M	crates/ui-egui/src/i18n/it.rs
M	crates/ui-egui/src/i18n/ja.rs
M	crates/ui-egui/src/i18n/ka.rs
M	crates/ui-egui/src/i18n/pl.rs
M	crates/ui-egui/src/i18n/pt_br.rs
M	crates/ui-egui/src/i18n/ru.rs
A	crates/ui-egui/src/i18n/sv.rs
M	crates/ui-egui/src/i18n/table.rs
M	crates/ui-egui/src/i18n/tests.rs
M	crates/ui-egui/src/i18n/uk.rs
M	crates/ui-egui/src/icons.rs
A	crates/ui-egui/src/key_dispatch.rs
M	crates/ui-egui/src/keys.rs
M	crates/ui-egui/src/lib.rs
A	crates/ui-egui/src/links_worker.rs
M	crates/ui-egui/src/menus.rs
M	crates/ui-egui/src/menus/bar.rs
M	crates/ui-egui/src/menus/context.rs
M	crates/ui-egui/src/menus/export.rs
M	crates/ui-egui/src/menus/invoke.rs
M	crates/ui-egui/src/menus/keys.rs
M	crates/ui-egui/src/menus/quick_apply.rs
M	crates/ui-egui/src/menus/run.rs
A	crates/ui-egui/src/menus/save_format_tests.rs
M	crates/ui-egui/src/menus/state.rs
A	crates/ui-egui/src/menus/successor_tests.rs
M	crates/ui-egui/src/menus/tables.rs
M	crates/ui-egui/src/menus/tests.rs
M	crates/ui-egui/src/menus/tree.rs
M	crates/ui-egui/src/menus/ui_commands.rs
D	crates/ui-egui/src/modal_drag.rs
M	crates/ui-egui/src/new_document.rs
A	crates/ui-egui/src/new_document/form.rs
A	crates/ui-egui/src/new_document/successor_tests.rs
M	crates/ui-egui/src/new_document/tests.rs
M	crates/ui-egui/src/object_control.rs
A	crates/ui-egui/src/object_control/successor_tests.rs
A	crates/ui-egui/src/object_style_dialog.rs
A	crates/ui-egui/src/object_style_dialog/successor_tests.rs
M	crates/ui-egui/src/package_dialog.rs
A	crates/ui-egui/src/package_dialog/successor_tests.rs
M	crates/ui-egui/src/panel_docking.rs
A	crates/ui-egui/src/panel_docking/command.rs
M	crates/ui-egui/src/panel_docking/tests.rs
M	crates/ui-egui/src/panels.rs
M	crates/ui-egui/src/panels/cell_stroke.rs
M	crates/ui-egui/src/panels/color_panel_tests.rs
M	crates/ui-egui/src/panels/conditions.rs
M	crates/ui-egui/src/panels/datamerge.rs
A	crates/ui-egui/src/panels/datamerge/successor_tests.rs
A	crates/ui-egui/src/panels/datamerge_preview_nav_port_tests.rs
M	crates/ui-egui/src/panels/font_menu.rs
M	crates/ui-egui/src/panels/font_menu_ui_tests.rs
M	crates/ui-egui/src/panels/glyphs.rs
A	crates/ui-egui/src/panels/glyphs/successor_tests.rs
M	crates/ui-egui/src/panels/interactive.rs
A	crates/ui-egui/src/panels/interactive_b.rs
A	crates/ui-egui/src/panels/interactive_tests_b.rs
M	crates/ui-egui/src/panels/layers.rs
M	crates/ui-egui/src/panels/library.rs
M	crates/ui-egui/src/panels/notes.rs
A	crates/ui-egui/src/panels/notes/successor_tests.rs
M	crates/ui-egui/src/panels/pages.rs
A	crates/ui-egui/src/panels/pages/framework.rs
A	crates/ui-egui/src/panels/pages/successor_tests.rs
M	crates/ui-egui/src/panels/pages/tests.rs
M	crates/ui-egui/src/panels/properties.rs
M	crates/ui-egui/src/panels/properties/document.rs
M	crates/ui-egui/src/panels/properties/flex.rs
A	crates/ui-egui/src/panels/properties/framework_test_kit.rs
M	crates/ui-egui/src/panels/properties/links.rs
M	crates/ui-egui/src/panels/properties/object.rs
M	crates/ui-egui/src/panels/properties/object_panels.rs
A	crates/ui-egui/src/panels/properties/successor_tests.rs
M	crates/ui-egui/src/panels/properties/tests.rs
M	crates/ui-egui/src/panels/properties/text.rs
M	crates/ui-egui/src/panels/properties/typography.rs
M	crates/ui-egui/src/panels/separations.rs
M	crates/ui-egui/src/panels/story.rs
M	crates/ui-egui/src/panels/styles.rs
A	crates/ui-egui/src/panels/successor_tests.rs
M	crates/ui-egui/src/panels/swatches.rs
M	crates/ui-egui/src/panels/table.rs
M	crates/ui-egui/src/panels/tabs.rs
M	crates/ui-egui/src/panels/typography.rs
M	crates/ui-egui/src/parent_canvas_tests.rs
A	crates/ui-egui/src/preflight_worker.rs
A	crates/ui-egui/src/preflight_worker/tests.rs
M	crates/ui-egui/src/prefs.rs
M	crates/ui-egui/src/prefs/tests.rs
M	crates/ui-egui/src/section_options.rs
M	crates/ui-egui/src/separations.rs
M	crates/ui-egui/src/services.rs
M	crates/ui-egui/src/shortcut_import.rs
M	crates/ui-egui/src/shortcuts_dialog.rs
M	crates/ui-egui/src/state.rs
M	crates/ui-egui/src/story_editor.rs
A	crates/ui-egui/src/story_editor/successor_tests.rs
M	crates/ui-egui/src/taskbar.rs
M	crates/ui-egui/src/tests.rs
M	crates/ui-egui/src/theme.rs
M	crates/ui-egui/src/toolbar.rs
A	crates/ui-egui/src/toolbar/successor_tests.rs
M	crates/ui-egui/src/toolbar/tests.rs
M	crates/ui-egui/src/updates_ui.rs
M	crates/ui-egui/src/widgets.rs
A	crates/ui-egui/src/window_frame_tests.rs
A	crates/ui-egui/src/windowing.rs
A	crates/ui-egui/tests/autocraft_regression_2396.rs
A	crates/ui-egui/tests/autocraft_regression_2439.rs
A	crates/ui-egui/tests/autocraft_regression_2471.rs
A	crates/ui-egui/tests/autocraft_regression_2577.rs
A	crates/ui-egui/tests/flatpak_updates.rs
A	crates/ui-egui/tests/it/initial_font_catalog.rs
M	crates/ui-egui/tests/it/main.rs
A	crates/ui-egui/tests/it/save_conflict.rs
A	crates/ui-egui/tests/it/thread_ports_2538.rs
M	docs/agents.md
M	docs/arabic-typography.md
M	docs/architecture.md
M	docs/cjk-typography.md
M	docs/cjk.md
M	docs/contributors.md
M	docs/control-protocol.md
M	docs/egui-037-migration-plan.md
M	docs/file-format-parity.md
M	docs/gaps.md
M	docs/graphic-layer-options.md
A	docs/linked-artwork.md
M	docs/localization-parity.md
M	docs/mcp.md
A	docs/multi-image-placement.md
A	docs/nightly-release-preparation.md
M	docs/parity-checklist.md
M	docs/pdf-backend.md
M	docs/roadmap.md
M	docs/target-app-parity.md
A	docs/testing-variable-fonts.md
M	docs/typography-parity.md
M	docs/ui-parity.md
M	docs/user/guides/create-a-document.md
A	packaging/linux/ai.storyteller.designcraft.thumbnailer
M	packaging/linux/flatpak-bundle.sh
M	packaging/linux/flatpak/ai.storyteller.designcraft.bundle.yml
M	packaging/linux/flatpak/ai.storyteller.designcraft.yml
M	packaging/linux/nfpm.yaml
A	packaging/linux/nightly-arch-launch.sh
A	packaging/linux/nightly-arch-tar-test.sh
A	packaging/linux/nightly-arch-tar.sh
A	packaging/linux/nightly-launch.sh
A	packaging/linux/nightly.sh
M	packaging/linux/package.sh
M	packaging/macos/Info.plist.in
M	packaging/macos/import-cert.sh
A	packaging/macos/nightly-lib.sh
A	packaging/macos/nightly-sign.sh
A	packaging/macos/nightly-verify.sh
A	packaging/macos/nightly.sh
A	packaging/macos/nightly_plist.py
A	packaging/macos/nightly_plist_tests.py
A	packaging/macos/nightly_sign_tests.py
M	packaging/macos/package.sh
A	packaging/nightly-archive-tests.py
A	packaging/nightly-archive.py
A	packaging/nightly-common.sh
A	packaging/nightly-launcher-tests.py
A	packaging/nightly-release-tests.py
A	packaging/nightly-tests.py
A	packaging/nightly_paths.py
A	packaging/windows/nightly-package-tests.ps1
A	packaging/windows/nightly-signing-tests.ps1
A	packaging/windows/nightly.ps1
M	packaging/windows/package.ps1
M	packaging/windows/sign.ps1
M	sonar-project.properties
M	xtask/src/main.rs
M	xtask/src/parity.rs
M	xtask/src/pdf_deps.rs
M	xtask/src/stats.rs
M	xtask/src/version.rs
~~~
