```
Compiling 1 file (.ex)
Warmup...
[debug] QUERY OK source="floats_test" db=91.4ms decode=3.9ms queue=166.6ms idle=0.0ms
SELECT TOP(10000) f0.[int_one], f0.[int_two], f0.[int_three], f0.[int_four], f0.[int_five], f0.[int_six], f0.[int_seven], f0.[int_eight], f0.[int_nine] FROM [floats_test] AS f0 []
[90m↳ Mix.Tasks.Profile.Fprof.profile_and_analyse/2, at: lib/mix/tasks/profile.fprof.ex:190[0m
Reading trace data...
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.....................[debug] QUERY OK source="floats_test" db=2686.0ms decode=139.8ms queue=4.3ms idle=195.2ms
SELECT TOP(10000) f0.[int_one], f0.[int_two], f0.[int_three], f0.[int_four], f0.[int_five], f0.[int_six], f0.[int_seven], f0.[int_eight], f0.[int_nine] FROM [floats_test] AS f0 []
[90m↳ :fprof.apply_start_stop/4, at: fprof.erl:213[0m
............................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
....................................
End of trace!
Processing data...
Creating output...
Done!

                                                                   CNT    ACC (ms)    OWN (ms)     
Total                                                           913951    7469.975    7287.849     
:fprof.apply_start_stop/4                                            0    7469.975       0.032     
anonymous fn/0 in :elixir_compiler_1.__FILE__/1                      1    7469.943       0.008     
SlowGoing.Run.fetch_all_ints/0                                       1    7469.935       0.022     
SlowGoing.Repo.all/1                                                 1    7469.867       0.005     
SlowGoing.Repo.all/2                                                 1    7469.862       0.022     
Ecto.Repo.Queryable.all/3                                            1    7469.682       0.023     
Ecto.Repo.Queryable.execute/4                                        1    7469.627       0.065     
Enum.map/2                                                           5    4632.802       0.026     
Enum."-map/2-lists^map/1-0-"/2                                   20005    4632.776     286.250     
Ecto.Repo.Preloader.query/6                                          1    4388.941       0.012     
anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4            10000    4242.289      91.559     
Ecto.Repo.Queryable.process/4                                   100000    4148.128     881.984     
Ecto.Repo.Queryable.process_args/4                               10000    4091.856      56.506     
Enum.map_reduce/3                                                10007    4034.502      56.159     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                      100007    3977.243    1324.443     
Ecto.Adapters.Tds.execute/5                                          1    2835.755       0.006     
Ecto.Adapters.SQL.execute/6                                          1    2835.749       0.014     
Ecto.Adapters.SQL.execute!/5                                         1    2835.730       0.009     
Ecto.Adapters.SQL.sql_call/5                                         1    2835.721       0.031     
Ecto.Adapters.Tds.Connection.execute/4                               1    2835.655       0.024     
DBConnection.prepare_execute/4                                       1    2835.503       0.024     
DBConnection.parsed_prepare_execute/5                                1    2830.201       0.017     
DBConnection.run/6                                                   1    2690.386       0.023     
DBConnection.run_prepare_execute/5                                   1    2689.441       0.016     
DBConnection.Holder.handle/4                                         2    2689.278       0.013     
DBConnection.Holder.handle_or_cleanup/5                              2    2689.265       0.029     
DBConnection.Holder.holder_apply/4                                   2    2689.215       0.038     
Tds.Protocol.msg_send/2                                              3    2687.875       0.136     
DBConnection.run_execute/5                                           1    2685.452       0.014     
Tds.Protocol.handle_execute/4                                        1    2684.381       0.037     
Tds.Protocol.send_query/2                                            1    2682.710       0.008     
Tds.Protocol.decode/2                                                3    2671.407       0.046     
Tds.Messages.parse/3                                                 3    2671.237       0.071     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4             90000    2602.208     503.440     
Tds.Tokens.decode_tokens/1                                           3    2526.041       0.016     
Tds.Tokens.decode_tokens/2                                       10012    2526.025     141.649     
Tds.Tokens.decode_row/2                                          10000    2379.666      92.614     
Tds.Tokens.decode_row_columns/2                                  10000    2282.176      55.985     
Tds.Tokens.decode_row_columns/3                                 100000    2224.965    1056.610     
Ecto.Type.adapter_load/3                                         90000    1229.861     819.005     
Tds.Tokens.decode_row_column/2                                   90000    1004.601     505.789     
Tds.Types.decode_data/2                                          90001     465.631     404.840     
Ecto.Type.of_base_type?/2                                        90000     385.967     378.347     
Ecto.Repo.Assoc.query/4                                              1     243.853       0.006     
:suspend                                                           728     182.126       0.000     
Enum.reduce/3                                                       10     145.852       0.055     
Enum."-reduce/3-lists^foldl/2-0-"/3                              10038     145.817     100.787     
Enum.reverse/1                                                   10012     141.788      93.154     
DBConnection.decode/4                                                1     139.798       0.019     
DBConnection.Query.decode/3                                          1     139.760       0.014     
DBConnection.Query.Tds.Query.decode/3                                1     139.729       0.023     
DBConnection.Query.Tds.Query.do_decode/3                         10001     139.685      97.943     
anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3             10000      95.830      54.176     
:garbage_collect                                                   340      95.473      95.473     
:lists.reverse/2                                                 10019      45.129      43.750     
anonymous fn/2 in Tds.Messages.parse/3                           10004      43.369      40.733     
Ecto.Repo.Queryable.preprocess/4                                 10000      41.153      40.356     
anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3          10000      40.575      39.629     
Tds.Protocol.msg_recv/1                                              3      13.435       0.071     
Tds.Protocol.msg_recv/2                                             76      11.236       1.577     
:gen_tcp.recv/2                                                     76      10.032       0.814     
:inet_tcp.recv/2                                                    76       8.064       0.407     
:prim_inet.recv/2                                                   76       7.657       0.385     
:prim_inet.recv0/3                                                  76       7.272       0.714     
DBConnection.log/4                                                   1       5.217       0.006     
DBConnection.log/5                                                   1       5.211       0.022     
DBConnection.log/2                                                   1       5.044       0.008     
anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                       1       5.036       0.004     
Ecto.Adapters.SQL.log/4                                              1       5.032       0.078     
:prim_inet.async_recv/3                                             76       4.867       1.037     
Logger.__do_log__/4                                                  2       4.640       0.023     
DBConnection.run_prepare/4                                           1       3.936       0.010     
DBConnection.prepare/4                                               1       3.890       0.017     
Tds.Protocol.handle_prepare/3                                        1       3.792       0.031     
Tds.Protocol.send_prepare/3                                          1       3.659       0.013     
:prim_inet.ctl_cmd/3                                                79       3.630       0.688     
:erlang.port_control/3                                              79       2.942       0.712     
:logger.macro_log/4                                                  1       2.646       0.006     
:logger.log_allowed/4                                                1       2.640       0.043     
Tds.Tokens.decode_colmetadata/2                                      2       2.616       0.017     
Tds.Tokens.decode_columns/2                                          2       2.599       0.011     
Tds.Tokens.decode_columns/3                                         20       2.588       0.197     
:logger.do_log_allowed/5                                             1       2.404       0.008     
:logger_backend.log_allowed/3                                        1       2.396       0.024     
Tds.Tokens.decode_column/1                                          18       2.363       0.255     
:logger_backend.call_handlers/3                                      3       2.296       0.059     
:erts_internal.port_control/3                                       79       2.230       2.034     
anonymous fn/7 in Ecto.Adapters.SQL.log/4                            1       1.967       0.005     
Ecto.Adapters.SQL.log_iodata/7                                       1       1.962       0.042     
Logger.Handler.log/2                                                 1       1.952       0.048     
Tds.Protocol.next_tds_pkg/2                                        188       1.683       0.996     
Tds.Protocol.handle_close/3                                          1       1.577       0.013     
Tds.Protocol.send_close/3                                            1       1.542       0.015     
Logger.Handler.truncate/2                                            1       1.459       0.010     
Logger.Utils.truncate/2                                              1       1.449       0.009     
Logger.Utils.truncate_n/2                                           76       1.440       0.350     
Logger.Utils.truncate_n_list/3                                      87       1.434       0.930     
:ets.update_element/3                                                4       1.421       1.421     
Tds.Tokens.decode_column_name/1                                     18       1.361       0.155     
Tds.Encoding.UCS2.to_string/1                                       19       1.270       0.106     
Tds.Protocol.next_tds_pkg/4                                        115       1.215       0.687     
Application.get_env/3                                               28       1.213       0.283     
:inet_db.lookup_socket/1                                            79       1.194       0.668     
Tds.Utils.decode_chars/2                                            19       1.164       0.188     
Tds.Messages.encode_msg/2                                            3       1.076       0.020     
Tds.Messages.encode/2                                                3       1.056       0.052     
Ecto.Query.Planner.query/5                                           1       0.974       0.016     
Tds.Messages.encode_rpc/2                                            2       0.873       0.020     
Ecto.Query.Planner.plan/3                                            1       0.870       0.035     
Tds.Messages.encode_rpc_params/2                                     6       0.853       0.055     
:application.get_env/3                                              28       0.823       0.249     
Kernel.inspect/2                                                     2       0.804       0.063     
Tds.Messages.encode_rpc_param/1                                      4       0.798       0.101     
Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.797       0.042     
Tds.Types.decode_info/1                                             19       0.791       0.455     
Ecto.Query.Planner.plan_cache/3                                      1       0.700       0.012     
Ecto.Query.Planner.traverse_cache/4                                  1       0.684       0.015     
Ecto.Adapters.SQL.log_ok_source/1                                    1       0.629       0.012     
Ecto.Query.Planner.traverse_exprs/4                                  1       0.620       0.006     
Kernel.inspect/1                                                     1       0.617       0.005     
:erlang.iolist_to_binary/1                                           8       0.603       0.466     
Tds.Encoding.UCS2.from_string/1                                      9       0.603       0.045     
:application.get_env/2                                              28       0.574       0.152     
Enum.reduce_while/3                                                  3       0.574       0.032     
Tds.Protocol.setopts/2                                               3       0.572       0.019     
Inspect.Algebra.to_doc/2                                             2       0.566       0.011     
Tds.Utils.encode_chars/2                                             9       0.558       0.095     
Inspect.inspect/2                                                    2       0.555       0.022     
:inet.setopts/2                                                      3       0.553       0.038     
Enumerable.reduce/3                                                  3       0.542       0.032     
:erlang.port_get_data/1                                             79       0.526       0.349     
Exception.format_mfa/3                                               1       0.526       0.028     
DBConnection.checkin/1                                               1       0.483       0.007     
anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4               13       0.482       0.112     
Inspect.BitString.inspect/2                                          1       0.481       0.023     
:prim_inet.setopts/2                                                 3       0.477       0.043     
DBConnection.Holder.checkin/1                                        1       0.476       0.012     
Enumerable.List.reduce/3                                             6       0.472       0.048     
DBConnection.Holder.done/4                                           1       0.458       0.025     
Macro.inspect_atom/2                                                 2       0.455       0.029     
DBConnection.checkout/3                                              1       0.439       0.046     
anonymous fn/4 in Tds.Protocol.msg_send/2                            3       0.424       0.031     
:application_controller.get_env/2                                   28       0.422       0.275     
:gen_tcp.send/2                                                      3       0.393       0.035     
Macro.inner_classify/1                                               2       0.391       0.090     
anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4               13       0.370       0.107     
DBConnection.ConnectionPool.checkout/3                               1       0.341       0.005     
:prim_inet.encode_opt_val/1                                          3       0.339       0.027     
DBConnection.Holder.checkout/3                                       1       0.336       0.026     
:inet_tcp.send/2                                                     3       0.318       0.016     
:prim_inet.enc_opt_val/2                                             6       0.312       0.030     
:prim_inet.send/3                                                    3       0.302       0.032     
Ecto.Adapters.SQL.log_time/4                                         4       0.298       0.081     
:prim_inet.enc_opt_val/4                                             3       0.296       0.075     
:prim_inet.enc_time/1                                               76       0.295       0.295     
:lists.member/2                                                     61       0.278       0.278     
Ecto.Query.Planner.merge_cache/6                                    13       0.263       0.116     
Code.Identifier.escape/3                                             1       0.261       0.005     
:ets.lookup/2                                                       36       0.257       0.257     
Code.Identifier.escape/4                                             1       0.256       0.006     
:erlang.port_command/3                                               3       0.255       0.027     
Code.Identifier.escape/5                                            12       0.250       0.162     
Keyword.get/3                                                       18       0.235       0.158     
Tds.Types.encode_data_type/1                                         4       0.233       0.022     
:erts_internal.port_command/3                                        3       0.228       0.228     
Logger.Utils.timestamp/2                                             1       0.223       0.012     
DBConnection.Holder.checkout/5                                       1       0.221       0.012     
:calendar.system_time_to_local_time/2                                1       0.211       0.017     
DBConnection.Holder.checkout_call/5                                  1       0.206       0.040     
Tds.Messages.transform/2                                             1       0.198       0.005     
Tds.Messages.transform/3                                            10       0.193       0.098     
:lists.reverse/1                                                    14       0.187       0.124     
Macro.classify_atom/1                                                1       0.177       0.009     
String.Tokenizer.tokenize/1                                          2       0.176       0.023     
String.printable?/2                                                  1       0.163       0.005     
Tds.Types.encode_data/3                                              4       0.161       0.036     
String.recur_printable?/2                                           12       0.158       0.110     
Access.get/2                                                         8       0.156       0.043     
System.convert_time_unit/3                                           4       0.154       0.062     
Tds.Types.encode_string_type/1                                       2       0.146       0.020     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.145       0.030     
:logger_backend.apply_filters/4                                      3       0.142       0.030     
Excoding.decode/2                                                   19       0.142       0.142     
DBConnection.LogEntry.new/5                                          1       0.138       0.009     
:calendar.system_time_to_universal_time/2                            1       0.137       0.011     
Tds.Tokens.decode_returnvalue/2                                      1       0.136       0.021     
Keyword.put/3                                                        4       0.134       0.040     
DBConnection.LogEntry.parse_times/2                                  1       0.129       0.019     
:logger_config.get/3                                                 2       0.127       0.045     
Tds.Protocol.message/3                                               3       0.124       0.061     
:lists.keyfind/3                                                    28       0.121       0.121     
:calendar.system_time_to_datetime/1                                  1       0.121       0.007     
String.Chars.to_string/1                                             3       0.118       0.038     
:logger.add_default_metadata/1                                       1       0.114       0.006     
:calendar.gregorian_seconds_to_datetime/1                            1       0.114       0.013     
Keyword.get/2                                                        6       0.114       0.033     
Access.get/3                                                         8       0.113       0.077     
:logger_backend.do_apply_filters/4                                   6       0.112       0.050     
Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.112       0.026     
:logger.add_default_metadata/2                                       4       0.108       0.063     
String.Tokenizer.continue/6                                         21       0.108       0.108     
Application.maybe_warn_on_app_env_key/2                             28       0.107       0.107     
Ecto.Adapters.SQL.last_non_ecto/3                                   19       0.104       0.104     
:calendar.gregorian_days_to_date/1                                   1       0.097       0.014     
Inspect.Opts.new/1                                                   2       0.096       0.024     
Map.get/2                                                           10       0.090       0.050     
:prim_inet.enc_value/3                                               3       0.085       0.014     
:prim_inet.type_value/3                                              3       0.084       0.015     
Excoding.encode/2                                                    9       0.084       0.084     
Ecto.Query.Planner.query_with_cache/8                                1       0.084       0.014     
:logger_config.get/2                                                 3       0.081       0.043     
Keyword.delete_key/2                                                10       0.077       0.077     
Tds.Types.to_atom/1                                                 19       0.075       0.075     
:maps.without/2                                                      1       0.074       0.009     
:prim_inet.enc_value_default/3                                       3       0.071       0.016     
:prim_inet.type_value_default/3                                      3       0.069       0.017     
Ecto.Query.Planner.plan_sources/2                                    1       0.068       0.032     
:lists.foldl/3                                                       1       0.065       0.012     
Tds.Types.encode_integer_type/1                                      2       0.065       0.032     
:erlang.convert_time_unit/3                                          5       0.064       0.042     
Tds.Messages.encode_packets/2                                        3       0.064       0.017     
Ecto.Query.Planner.query_lookup/6                                    1       0.064       0.010     
:io_lib_format.fwrite_g/1                                            4       0.063       0.037     
Tds.Parameter.prepared_params/1                                      1       0.059       0.017     
:erlang.universaltime_to_localtime/1                                 1       0.057       0.057     
:erlang.atom_to_binary/1                                             4       0.056       0.036     
:calendar.day_to_year/1                                              1       0.056       0.019     
Tds.Utils.use_elixir_calendar_types/1                                3       0.056       0.017     
:prim_inet.enc_value_1/3                                             3       0.055       0.015     
Inspect.Algebra.color/3                                              2       0.054       0.017     
Ecto.Repo.Registry.lookup/1                                          2       0.053       0.022     
DBConnection.Query.impl_for!/1                                       4       0.053       0.035     
:prim_inet.type_value_1/3                                            3       0.052       0.014     
Process.put/2                                                        4       0.052       0.034     
Logger.Handler.notify/2                                              1       0.052       0.009     
Inspect.Algebra.format/2                                             2       0.052       0.012     
DBConnection.Holder.abs_timeout/2                                    1       0.052       0.016     
IO.ANSI.light_black/0                                                1       0.051       0.012     
SlowGoing.Platform.FloatsTest.__schema__/1                           3       0.049       0.049     
Logger.__should_log__/2                                              1       0.049       0.016     
Ecto.Query.Planner.finalize_cache/3                                  1       0.049       0.028     
String.decrement/1                                                  11       0.048       0.048     
Macro.operator?/2                                                    4       0.048       0.033     
Ecto.Adapters.SQL.log_measurements/3                                 4       0.048       0.028     
:lists.foldl_1/3                                                     4       0.047       0.034     
Tds.Messages.encode_packets/3                                        3       0.047       0.035     
DBConnection.event/2                                                 3       0.047       0.029     
Code.Identifier.escape_char/1                                       11       0.046       0.046     
:logger.default/1                                                    3       0.045       0.022     
String.Tokenizer.validate/2                                          2       0.045       0.018     
Logger.Handler.threshold/1                                           1       0.045       0.015     
Kernel.struct/2                                                      2       0.045       0.011     
Map.get/3                                                           11       0.044       0.044     
:gen_event.notify/2                                                  1       0.043       0.006     
IO.ANSI.reset/0                                                      1       0.043       0.009     
Code.Identifier.escape_map/1                                        11       0.042       0.042     
:elixir_config.identifier_tokenizer/0                                2       0.041       0.025     
:prim_inet.enc_value_2/2                                             3       0.040       0.027     
Inspect.Algebra.format/3                                             6       0.040       0.040     
:telemetry.execute/3                                                 1       0.039       0.012     
Ecto.Query.Planner.cast_and_merge_params/5                           3       0.039       0.014     
:prim_inet.type_value_2/2                                            3       0.038       0.026     
:inet."-setopts/2-lc$^0/1-0-"/1                                      6       0.038       0.038     
anonymous fn/2 in Tds.Messages.parse/3                               5       0.038       0.028     
Enumerable.impl_for!/1                                               3       0.038       0.025     
:persistent_term.get/2                                               7       0.037       0.037     
:gen_event.send/2                                                    1       0.037       0.037     
System.normalize_time_unit/1                                         9       0.037       0.037     
DBConnection.LogEntry.parse_time/2                                   5       0.037       0.032     
DBConnection.encode/5                                                1       0.037       0.012     
:erlang.monotonic_time/0                                             6       0.036       0.036     
String.Chars.impl_for!/1                                             3       0.036       0.023     
DBConnection.describe/4                                              1       0.036       0.009     
:logger_filters.domain/2                                             1       0.035       0.012     
DBConnection.parse/3                                                 1       0.035       0.008     
Kernel.struct/3                                                      2       0.034       0.009     
Logger.Handler.form_fa/2                                             1       0.033       0.015     
Inspect.List.inspect/2                                               1       0.033       0.006     
Tds.Tokens.decode_doneproc/2                                         2       0.032       0.023     
Ecto.Query.Planner.plan_wheres/2                                     1       0.030       0.013     
:logger.allow/2                                                      1       0.029       0.007     
:calendar.dty/5                                                      1       0.029       0.014     
Enum.map_join/3                                                      1       0.029       0.016     
Code.Identifier.extract_anonymous_fun_parent/1                       1       0.029       0.012     
:erlang.send/2                                                       1       0.028       0.028     
List.to_string/1                                                     1       0.028       0.011     
:calendar.year_day_to_date/2                                         1       0.027       0.016     
String.Chars.Integer.to_string/1                                     2       0.027       0.019     
Process.get/2                                                        6       0.027       0.027     
Inspect.Opts.default_inspect_fun/0                                   2       0.027       0.018     
Ecto.Queryable.to_query/1                                            1       0.027       0.012     
DBConnection.Query.parse/2                                           1       0.027       0.011     
DBConnection.Query.describe/2                                        1       0.027       0.011     
:prim_inet.type_opt/2                                                3       0.026       0.015     
:erlang.float_to_list/2                                              4       0.026       0.026     
DBConnection.meter/1                                                 1       0.026       0.008     
:prim_inet.enum_val/2                                                6       0.025       0.025     
:maps.get/3                                                          6       0.025       0.025     
GenServer.whereis/1                                                  2       0.025       0.009     
Ecto.Query.Planner.attach_prefix/2                                   1       0.025       0.010     
DBConnection.Query.encode/3                                          1       0.025       0.010     
System.monotonic_time/1                                              1       0.024       0.014     
:maps.remove/2                                                       5       0.023       0.023     
:erlang.++/2                                                         5       0.023       0.023     
Logger.Filter.process_level/2                                        1       0.023       0.012     
:logger_config.allow/2                                               1       0.022       0.011     
:erts_internal.time_unit/0                                           4       0.022       0.022     
:erlang.process_info/2                                               1       0.022       0.022     
DBConnection.Holder.start_deadline/5                                 1       0.022       0.009     
:erlang.setelement/3                                                 5       0.021       0.021     
:erlang.integer_to_binary/1                                          5       0.021       0.021     
Ecto.Adapters.SQL.get_conn_or_pool/1                                 1       0.021       0.012     
DBConnection.Holder.cancel_deadline/1                                1       0.021       0.009     
:maps.to_list/1                                                      1       0.020       0.011     
:logger_config.table_key/1                                           5       0.020       0.020     
:erlang.atom_to_binary/2                                             4       0.020       0.020     
Map.new/1                                                            1       0.020       0.012     
:maps.merge/2                                                        4       0.019       0.019     
:logger_filters.filter_domain/4                                      1       0.019       0.006     
:calendar.is_leap_year/1                                             2       0.019       0.012     
Inspect.impl_for!/1                                                  2       0.019       0.010     
Enum.find/3                                                          1       0.019       0.005     
Ecto.Adapters.Tds.Connection.prepare_params/1                        1       0.019       0.010     
:telemetry_handler_table.list_for_event/1                            1       0.018       0.010     
:logger.timestamp/0                                                  1       0.018       0.010     
:logger.proc_meta/0                                                  1       0.018       0.011     
:erlang.put/2                                                        4       0.018       0.018     
Tds.Tokens.decode_done/2                                             4       0.018       0.018     
List.first/1                                                         2       0.018       0.011     
Inspect.Algebra.group/1                                              2       0.018       0.010     
DBConnection.Query.impl_for/1                                        4       0.018       0.018     
:unicode.characters_to_binary/1                                      1       0.017       0.009     
:logger.tid/0                                                        1       0.017       0.010     
:lists.keymember/3                                                   4       0.017       0.017     
String.Chars.Tds.Query.to_string/1                                   1       0.017       0.012     
Ecto.Query.Planner.prepend_if/3                                      4       0.017       0.017     
Ecto.Query.Planner.plan_combinations/2                               1       0.017       0.008     
DBConnection.Holder.checkout_result/3                                1       0.017       0.008     
:counters.add/3                                                      1       0.016       0.011     
Process.whereis/1                                                    1       0.016       0.010     
:prim_inet.send_recv_reply/2                                         3       0.015       0.015     
Tds.Parameter.option_flags/1                                         4       0.015       0.015     
Keyword.fetch/2                                                      1       0.015       0.011     
:logger_config.less_or_equal_level/2                                 3       0.014       0.014     
:counters.get/2                                                      1       0.014       0.010     
Tds.Tokens.decode_doneinproc/2                                       1       0.014       0.010     
Exception.format_arity/1                                             1       0.014       0.010     
Enum.find_list/3                                                     1       0.014       0.010     
:logger_filters.is_prefix/3                                          1       0.013       0.009     
:erlang.start_timer/4                                                1       0.013       0.013     
Tds.Protocol.mark_ready/1                                            3       0.013       0.013     
String.Chars.impl_for/1                                              3       0.013       0.013     
Process.delete/1                                                     1       0.013       0.009     
Keyword.put_new/3                                                    1       0.013       0.009     
Enumerable.impl_for/1                                                3       0.013       0.013     
Ecto.Adapters.SQL.log_stacktrace_info/1                              1       0.013       0.009     
:prim_inet.enc_opt/1                                                 3       0.012       0.012     
:ets.give_away/3                                                     1       0.012       0.012     
:erlang.cancel_timer/2                                               1       0.012       0.012     
:calendar.dy/1                                                       3       0.012       0.012     
Tds.Messages.encode_header/4                                         3       0.012       0.012     
Ecto.Query.Planner.source_cache/2                                    1       0.012       0.009     
Ecto.Query.Planner.plan_assocs/1                                     1       0.012       0.009     
:prim_inet.type_opt_1/1                                              3       0.011       0.011     
Tds.Types.int_type_size/1                                            3       0.011       0.011     
Logger.get_process_level/1                                           1       0.011       0.006     
Ecto.Queryable.impl_for!/1                                           1       0.011       0.007     
Ecto.Query.Planner.merge_cache/3                                     3       0.011       0.011     
:erlang.atom_to_list/1                                               2       0.010       0.010     
Ecto.Query.Planner.plan_from/2                                       1       0.010       0.005     
:lists.foreach/2                                                     1       0.009       0.005     
:ets.lookup_element/3                                                1       0.009       0.009     
Tds.Tokens.decode_returnstatus/2                                     2       0.009       0.009     
Tds.Parameter.name/2                                                 1       0.009       0.006     
Process.get/1                                                        1       0.009       0.006     
Macro.valid_alias?/1                                                 2       0.009       0.009     
List.wrap/1                                                          2       0.009       0.009     
Inspect.impl_for/1                                                   2       0.009       0.009     
Enum.map_intersperse/3                                               1       0.009       0.005     
Ecto.Query.Planner.plan_joins/4                                      1       0.009       0.006     
:unicode.characters_to_binary/2                                      1       0.008       0.008     
:os.system_time/1                                                    1       0.008       0.008     
:maps.from_list/1                                                    1       0.008       0.008     
SlowGoing.Repo.prepare_opts/2                                        1       0.008       0.005     
Inspect.Algebra.group/2                                              2       0.008       0.008     
Ecto.Query.Planner.expr_to_cache/1                                   2       0.008       0.008     
DBConnection.past_event/3                                            2       0.008       0.008     
Code.Identifier.unary_op/1                                           2       0.008       0.008     
:logger.get_process_metadata/0                                       1       0.007       0.007     
:ets.whereis/1                                                       1       0.007       0.007     
:erlang.monitor/2                                                    1       0.007       0.007     
:erlang.min/2                                                        1       0.007       0.007     
:calendar.is_leap_year1/1                                            2       0.007       0.007     
List.first/2                                                         2       0.007       0.007     
Code.Identifier.binary_op/1                                          2       0.007       0.007     
:erlang.whereis/1                                                    1       0.006       0.006     
:erlang.monotonic_time/1                                             1       0.006       0.006     
:erlang.demonitor/2                                                  1       0.006       0.006     
Ecto.Query.Planner.build_meta/2                                      1       0.006       0.006     
Ecto.Adapters.SQL.sql_color/1                                        1       0.006       0.006     
:erts_internal.map_next/3                                            1       0.005       0.005     
:erlang.max/2                                                        1       0.005       0.005     
:erlang.list_to_tuple/1                                              1       0.005       0.005     
:erlang.group_leader/0                                               1       0.005       0.005     
:atomics.add/3                                                       1       0.005       0.005     
SlowGoing.Repo.prepare_query/3                                       1       0.005       0.005     
Logger.Handler.erlang_level_to_elixir_level/1                        1       0.005       0.005     
Ecto.Repo.Queryable.preprocessor/3                                   1       0.005       0.005     
Ecto.Query.Planner.plan_source/3                                     1       0.005       0.005     
Ecto.Query.Planner.ensure_select/2                                   1       0.005       0.005     
Ecto.Adapters.SQL.with_log/3                                         1       0.005       0.005     
Ecto.Adapters.SQL.put_source/2                                       1       0.005       0.005     
DBConnection.handle_common_result/3                                  1       0.005       0.005     
:maps.to_list_internal/1                                             1       0.004       0.004     
:logger_filters.on_match/2                                           1       0.004       0.004     
:lists.prefix/2                                                      1       0.004       0.004     
:lists.foreach_1/2                                                   1       0.004       0.004     
:erlang.make_ref/0                                                   1       0.004       0.004     
:erlang.erase/1                                                      1       0.004       0.004     
:calendar.seconds_to_time/1                                          1       0.004       0.004     
:atomics.get/2                                                       1       0.004       0.004     
anonymous fn/1 in Tds.Protocol.message/3                             1       0.004       0.004     
Map.get_lazy/3                                                       1       0.004       0.004     
Logger.Handler.elixir_level_to_erlang_level/1                        1       0.004       0.004     
Logger.Handler.do_log/4                                              1       0.004       0.004     
Logger.Filter.silence_logger_exit/2                                  1       0.004       0.004     
Logger.add_elixir_domain/1                                           1       0.004       0.004     
anonymous fn/2 in Kernel.struct/2                                    1       0.004       0.004     
Enum.unzip/1                                                         1       0.004       0.004     
Enum.map_intersperse_list/3                                          1       0.004       0.004     
Ecto.Repo.Queryable.postprocessor/4                                  1       0.004       0.004     
Ecto.Queryable.Ecto.Query.to_query/1                                 1       0.004       0.004     
Ecto.Queryable.impl_for/1                                            1       0.004       0.004     
Ecto.Query.Planner.plan_select/2                                     1       0.004       0.004     
Ecto.Query.Planner.plan_ctes/2                                       1       0.004       0.004     
Ecto.Adapters.SQL.log_ok_error/1                                     1       0.004       0.004     
Ecto.Adapters.SQL.key/1                                              1       0.004       0.004     
DBConnection.Query.Tds.Query.parse/2                                 1       0.004       0.004     
DBConnection.Query.Tds.Query.describe/2                              1       0.004       0.004     
DBConnection.entry_result/1                                          1       0.004       0.004     
:calendar.year_day_to_date2/2                                        1       0.003       0.003     
Tds.Parameter.do_name/3                                              1       0.003       0.003     
SlowGoing.Repo.default_options/1                                     1       0.003       0.003     
Ecto.Query.Planner.plan_joins/8                                      1       0.003       0.003     
Ecto.Query.Planner.plan_assocs/3                                     1       0.003       0.003     
DBConnection.Query.Tds.Query.encode/3                                1       0.003       0.003     
DBConnection.log_result/1                                            1       0.003       0.003     
:undefined                                                           0       0.000       0.000     
```