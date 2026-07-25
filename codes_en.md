# CodeYmate Code Directory Structure

> Flutter 3.x / Dart 3.11 desktop Git client, based on Spring-MVC layered architecture

## Top-Level Structure

```
codeymate/
├── lib/                          # Main source code
├── test/                         # Test code
├── docs/                         # Documentation
├── scripts/                      # Build/tool scripts
├── _build_tools/                 # Build toolchain
├── bin/                          # Binary runtime
├── macos/                        # macOS platform configuration
├── windows/                      # Windows platform configuration
├── linux/                        # Linux platform configuration
├── pubspec.yaml                  # Flutter project configuration
└── pubspec.lock
```

## lib/ — Main Source Code (188 .dart files)

### Entry Point

```
lib/
└── main.dart                     # Application entry point
```

### lib/src/app/ — Application Layer Configuration

```
lib/src/app/
├── app_environment.dart          # Application environment configuration
├── app_lifecycle.dart            # Application lifecycle management
├── app_shell.dart                # Application shell / routing
├── build_config.dart             # Build config (store / official version)
├── module_logger.dart            # Module logging
├── settings_service.dart         # Settings service
├── injection/                    # Dependency injection
│   ├── injection.dart            # DI container initialization
│   ├── injection.config.dart     # DI auto-generated configuration
│   └── modules/
│       └── git_module.dart       # Git dependency module registration
├── language/
│   └── language_service.dart     # Internationalization service
└── theme/                        # Themes
    ├── app_colors.dart           # Color definitions
    ├── app_theme.dart            # Theme configuration
    ├── syntax_theme_loader.dart  # Syntax highlight theme loader
    └── theme_service.dart        # Theme service (light / dark toggle)
```

### lib/src/application/ — Application Layer (Service + ViewModel)

```
lib/src/application/
├── models/                       # Application models
│   ├── sidebar_view.dart         # Sidebar view model
│   └── workspace_models.dart     # Workspace models
├── services/                     # Service layer — use case orchestration (10 files)
│   ├── file_system_service.dart  # File system service
│   ├── find_in_files_service.dart # In-file search service
│   ├── git_commands.dart         # Git command wrapper
│   ├── git_history_service.dart  # Git history service
│   ├── license_service.dart      # License / activation service
│   ├── preview_service.dart      # 90-day trial preview service
│   ├── quick_open_query_parser.dart # Quick open query parser
│   ├── quick_open_service.dart   # Quick open service
│   ├── source_control_service.dart # Source control service
│   └── workspace_loader.dart     # Workspace loader
└── viewmodels/                   # ViewModel layer — ChangeNotifier (13 files)
    ├── viewmodels.dart           # Unified exports
    └── ide/
        ├── branches_viewmodel.dart       # Branch management
        ├── clone_https_viewmodel.dart    # HTTPS clone
        ├── clone_ssh_viewmodel.dart      # SSH clone
        ├── file_watch_viewmodel.dart     # File watching
        ├── files_viewmodel.dart          # File browsing
        ├── find_in_files_viewmodel.dart  # In-file search
        ├── git_account_settings_viewmodel.dart # Git account settings
        ├── git_history_viewmodel.dart    # Git history
        ├── git_state_viewmodel.dart      # Git state
        ├── ide_viewmodel.dart            # IDE core
        ├── quick_open_viewmodel.dart     # Quick open
        ├── source_control_viewmodel.dart # Source control
        └── workspace_viewmodel.dart      # Workspace
```

### lib/src/domain/ — Domain Layer (Interfaces + Entities)

```
lib/src/domain/
├── entities/                     # Domain entities (17 files)
│   ├── clone_probe_result.dart
│   ├── ed25519_key_pair.dart
│   ├── file_node.dart
│   ├── find_in_files_models.dart
│   ├── git_account_record.dart
│   ├── git_changed_file_key.dart
│   ├── git_history_models.dart
│   ├── git_models.dart
│   ├── git_push_failure_interpretation.dart
│   ├── git_repository_binding.dart
│   ├── git_ssh_account_record.dart
│   ├── ide_controller_types.dart
│   ├── opened_file.dart
│   ├── preview_status.dart
│   ├── project_info.dart
│   ├── quick_open_models.dart
│   └── workspace.dart
├── exceptions/
│   └── git_exceptions.dart
└── repositories/                 # Gateway interfaces (14 files)
    ├── activation_service.dart
    ├── clone_gateway.dart
    ├── file_system_gateway.dart
    ├── git_account_gateway.dart
    ├── git_cli_service.dart
    ├── git_credential_gateway.dart
    ├── git_push_interaction_handler.dart
    ├── git_remote_cli_service.dart
    ├── git_repository_gateway.dart
    ├── git_ssh_account_gateway.dart
    ├── git_ssh_key_gateway.dart
    ├── projects_gateway.dart
    ├── quick_open_state_store_gateway.dart
    ├── security_scoped_access_gateway.dart
    └── ssh_key_generator_gateway.dart
```

### lib/src/infrastructure/ — Infrastructure Layer (Gateway Implementations)

```
lib/src/infrastructure/
├── treesitter_runtime.dart       # Tree-sitter runtime
├── git/                          # Git infrastructure (27 files)
│   ├── git.dart                  # Git module exports
│   ├── git_cli.dart              # Git CLI adapter
│   ├── git_cli_repository.dart   # Git repository operation implementation
│   ├── git_cli_repository_helpers.dart
│   ├── git_push.dart             # Push operation
│   ├── git_push_error_interpreter.dart
│   ├── git_push_git2dart.dart    # git2dart push adapter
│   ├── git_account_binding_service.dart
│   ├── git_account_service_2.dart
│   ├── git_credential_resolver.dart
│   ├── git_ssh_account_service.dart
│   ├── git_ssh_key_service.dart
│   ├── git2dart_fetch_service.dart
│   ├── git2dart_runtime.dart
│   ├── git2dart_ssh_credential_resolver.dart
│   ├── ed25519_key_generator.dart
│   ├── rsa_key_generator.dart
│   ├── ssh_key_parser.dart
│   ├── https/
│   │   └── https_clone_service.dart
│   ├── local/                    # Local Git output parsing
│   │   ├── git_utils.dart
│   │   ├── parse_blame.dart
│   │   ├── parse_branch.dart
│   │   ├── parse_commit.dart
│   │   ├── parse_diff.dart
│   │   └── parse_status.dart
│   └── ssh/
│       └── ssh_clone_service.dart
├── iap/                          # In-app purchase
│   ├── app_store_activation_service.dart
│   └── iap_channel.dart
├── persistence/                  # Local persistence
│   ├── app_preferences_store.dart
│   ├── projects_repository.dart
│   └── quick_open_state_store.dart
└── platform/
    └── macos_security_scoped_access.dart
```

### lib/src/presentation/ — Presentation Layer (Widgets)

```
lib/src/presentation/
└── screens/
    ├── welcome_screen.dart       # Welcome page
    ├── ide_screen.dart           # IDE main screen
    └── ide/
        ├── widgets_common.dart   # Common widgets
        ├── activation/           # Activation dialogs
        │   └── activation_dialog.dart
        ├── clone/                # Clone repository dialogs (4 files)
        │   ├── clone_repo_dialog.dart
        │   ├── clone_repo_dialog_helpers.dart
        │   ├── clone_repo_ssh_dialog.dart
        │   └── clone_repo_ssh_dialog_helpers.dart
        ├── editor/               # Code editor (23 files)
        │   ├── editor.dart           # Editor main component
        │   ├── editor_tabs.dart      # File tabs
        │   ├── file_tab.dart         # Single tab
        │   ├── content2.dart         # Editor content area
        │   ├── diff_adapter2.dart    # Diff adapter
        │   ├── code_find_controls.dart   # Find controls
        │   ├── empty_states.dart         # Empty states
        │   ├── highlight_language_picker.dart
        │   ├── image_review.dart         # Image preview
        │   ├── incremental_highlighter.dart
        │   ├── ipynb.dart / ipynb_widgets.dart    # Jupyter Notebook
        │   ├── markdown.dart / markdown_widgets.dart / markdown_html_builder.dart / markdownx.dart / markdownx_code_block.dart  # Markdown
        │   ├── pdf.dart              # PDF preview
        │   ├── source_control_blame_re_editor.dart / source_control_diff_re_editor.dart / source_control_diff_re_editor_widgets.dart  # Blame/Diff
        │   ├── diff/                 # Diff algorithm library
        │   │   ├── DiffClass.dart
        │   │   ├── DiffMatchPatch.dart
        │   │   ├── DMPClass.dart
        │   │   └── PatchClass.dart
        │   └── tree_sitter/          # Tree-sitter syntax highlighting
        │       ├── base_highlighter.dart
        │       └── tree_sitter_*.dart (various language highlighters)
        ├── explorer/              # File explorer (3 files)
        │   ├── explorer.dart
        │   ├── file_tree_view.dart
        │   └── branch_selector.dart
        ├── find_in_files/         # In-file search
        ├── git_history/           # Git history panel (14 files)
        │   ├── git_history_panel.dart
        │   ├── git_history_dialogs.dart
        │   ├── git_history_text_utils.dart
        │   ├── git_history_common_widgets.dart
        │   ├── git_history_constants.dart
        │   ├── git_account_dialogs.dart
        │   ├── git_tag_panel.dart
        │   ├── models/
        │   │   └── git_history_models.dart
        │   ├── services/
        │   └── widgets/
        │       ├── git_history_console.dart
        │       ├── git_history_commits.dart
        │       ├── git_history_header.dart
        │       ├── git_history_graph.dart
        │       ├── git_history_branches.dart
        │       ├── git_history_file_row.dart
        │       ├── git_history_commit_details.dart
        │       └── git_tag_info_panel.dart
        ├── quick_open/            # Quick open
        ├── settings/              # Settings panel (6 files)
        │   ├── settings_panel.dart
        │   ├── ide_settings_panel.dart
        │   ├── git_settings_panel.dart
        │   ├── keyboard_shortcuts_panel.dart
        │   ├── plugin_settings_panel.dart
        │   └── git_account/
        │       ├── https_account.dart
        │       ├── ssh_key.dart
        │       └── ssh_key_widgets.dart
        ├── source_control/        # Source control panel (22 files)
        │   ├── source_control_panel.dart
        │   ├── source_control_panel_dialogs.dart
        │   ├── source_control_panel_helpers.dart
        │   ├── source_control_panel_snapshots.dart
        │   ├── source_control_conflicts_3.dart
        │   ├── source_control_conflicts_3_widgets.dart
        │   ├── amend_toggle.dart
        │   ├── change_group.dart
        │   ├── changed_file_row.dart
        │   ├── commit_actions.dart
        │   ├── conflict_card.dart
        │   ├── count_chip.dart
        │   ├── inline_message.dart
        │   ├── inline_notice.dart
        │   ├── push_actions.dart
        │   ├── repository_card.dart
        │   ├── shared_types.dart
        │   └── states/            # State machine pattern
        │       ├── commit_state.dart
        │       ├── conflict_state.dart
        │       ├── empty_state.dart
        │       ├── push_state.dart
        │       ├── push_substate.dart
        │       ├── source_control_state.dart
        │       ├── state_context.dart
        │       ├── state_panel_bridge.dart
        │       └── state_render_context.dart
        └── title_bar/             # Title bar (5 files)
            ├── title_bar.dart
            ├── menu.dart
            ├── sidebar.dart
            ├── window_buttons.dart
            └── workspace_tabs.dart
```

### lib/ Asset Files

```
lib/
├── assets/
│   └── highlight/                # highlight.js themes
│       ├── github-dark.min.css
│       ├── github.min.css
│       └── highlight.min.js
├── env/                          # Runtime configuration & data
│   ├── *.json                    # Persisted data (git_account, projects, settings, etc.)
│   ├── *.yaml                    # Language packs (system_lang_*.yaml)
│   ├── dark.yaml / light.yaml    # Theme configs
│   ├── syntax/                   # Syntax highlight themes (dark/light, 26 languages each)
│   └── ssh/                      # SSH keys
├── images/                       # Image assets
│   ├── *.png                     # Logos, theme previews
│   └── svg/                      # 52 SVG icons
```

## test/ — Test Code (14 files)

```
test/
├── ioc_smoke_test.dart               # DI container smoke test
├── editor_utils_test.dart            # Editor utility function tests
├── ed25519_key_generator_test.dart   # ED25519 key generator tests
├── git_credential_resolver_test.dart # Git credential resolver tests
├── application/
│   ├── services/
│   │   ├── file_system_service_test.dart
│   │   └── git_history_service_test.dart
│   └── viewmodels/
│       ├── branches_viewmodel_test.dart
│       ├── clone_https_viewmodel_test.dart
│       ├── ide_viewmodel_test.dart
│       └── source_control_viewmodel_test.dart
├── domain/
│   └── git_cli_service_test.dart
├── infrastructure/
│   └── git/
│       ├── git_push_error_interpreter_test.dart
│       └── git_remote_cli_service_test.dart
└── presentation/
    └── source_control_panel_test.dart
```

## Architecture Layer Statistics

| Layer | File Count | Responsibility |
|------|--------|------|
| **app/** (configuration) | 11 | DI, theme, language, lifecycle |
| **application/services/** | 10 | Use case orchestration, business logic |
| **application/viewmodels/** | 13 | ChangeNotifier state management |
| **domain/entities/** | 17 | Domain entity definitions |
| **domain/repositories/** | 14 | Gateway abstract interfaces |
| **infrastructure/** | 33 | Gateway implementations, persistence, IAP |
| **presentation/** | ~80 | Widget UI components |
| **asset files** | ~90 | Configuration, themes, images, SVGs |
| **test/** | 14 | Unit / Widget tests |
