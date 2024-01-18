When I profile the following Ecto query:

```elxir
from(f in FloatsTest, select [f.float_one,f.float_two,f.float_three,f.float_four,f.float_five,f.float_six,f.float_seven,f.float_eight,f.float_nine,f.int_one,f.int_two,f.int_three], limit: 10000) |> Repo.all()
```

I get the following results:
```
Compiling 1 file (.ex)
Warmup...
[debug] QUERY OK source="floats_test" db=1543.8ms decode=3.0ms queue=11.6ms idle=14.8ms
SELECT TOP(10000) f0.[float_one], f0.[float_two], f0.[float_three] FROM [floats_test] AS f0 []
[90m↳ Mix.Tasks.Profile.Fprof.profile_and_analyse/2, at: lib/mix/tasks/profile.fprof.ex:190[0m
Reading trace data...
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
............[debug] QUERY OK source="floats_test" db=4117.6ms decode=146.8ms queue=3.6ms idle=1635.4ms
SELECT TOP(10000) f0.[float_one], f0.[float_two], f0.[float_three] FROM [floats_test] AS f0 []
[90m↳ :fprof.apply_start_stop/4, at: fprof.erl:213[0m
.....................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..................................................
...................................
End of trace!
Processing data...
Creating output...
Done!

                                                                   CNT    ACC (ms)    OWN (ms)     
Total                                                           473190    6310.728    6161.818     
:fprof.apply_start_stop/4                                            0    6310.728       0.026     
anonymous fn/0 in :elixir_compiler_1.__FILE__/1                      1    6310.702       0.008     
SlowGoing.Run.fetch_float_one_two_three/0                            1    6310.694       0.021     
SlowGoing.Repo.all/1                                                 1    6310.663       0.006     
SlowGoing.Repo.all/2                                                 1    6310.657       0.024     
Ecto.Repo.Queryable.all/3                                            1    6310.472       0.021     
Ecto.Repo.Queryable.execute/4                                        1    6310.420       0.056     
Ecto.Adapters.Tds.execute/5                                          1    4273.099       0.006     
Ecto.Adapters.SQL.execute/6                                          1    4273.093       0.012     
Ecto.Adapters.SQL.execute!/5                                         1    4273.076       0.010     
Ecto.Adapters.SQL.sql_call/5                                         1    4273.066       0.027     
Ecto.Adapters.Tds.Connection.execute/4                               1    4273.009       0.025     
DBConnection.prepare_execute/4                                       1    4272.852       0.022     
DBConnection.parsed_prepare_execute/5                                1    4268.044       0.015     
DBConnection.run/6                                                   1    4121.214       0.024     
DBConnection.run_prepare_execute/5                                   1    4119.993       0.016     
DBConnection.Holder.handle/4                                         2    4119.822       0.012     
DBConnection.Holder.handle_or_cleanup/5                              2    4119.810       0.033     
DBConnection.Holder.holder_apply/4                                   2    4119.755       0.040     
Tds.Protocol.msg_send/2                                              3    4117.638       0.170     
DBConnection.run_execute/5                                           1    4116.665       0.015     
Tds.Protocol.handle_execute/4                                        1    4114.838       0.035     
Tds.Protocol.send_query/2                                            1    4113.009       0.010     
Tds.Protocol.decode/2                                                3    4101.123       0.047     
Tds.Messages.parse/3                                                 3    4100.944       0.079     
Tds.Tokens.decode_tokens/1                                           3    3946.402       0.019     
Tds.Tokens.decode_tokens/2                                       10012    3946.383     147.626     
Tds.Tokens.decode_row/2                                          10000    3795.600      91.705     
Tds.Tokens.decode_row_columns/2                                  10000    3702.259      55.651     
Tds.Tokens.decode_row_columns/3                                  40000    3645.543     452.721     
Tds.Tokens.decode_row_column/2                                   30000    2623.559     171.856     
Tds.Types.decode_data/2                                          30001    2446.424    1724.635     
Enum.map/2                                                           5    2036.207       0.028     
Enum."-map/2-lists^map/1-0-"/2                                   20005    2036.179     287.211     
Ecto.Repo.Preloader.query/6                                          1    1787.175       0.013     
anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4            10000    1641.183      93.476     
Ecto.Repo.Queryable.process/4                                    40000    1544.497     336.340     
Ecto.Repo.Queryable.process_args/4                               10000    1486.992      56.684     
Enum.map_reduce/3                                                10007    1428.954      56.599     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                       40007    1371.311     478.443     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4             30000     879.656     169.443     
:garbage_collect                                                  9356     861.185     861.185     
:lists.member/2                                                  30025     601.038     173.861     
Enum.reverse/1                                                   10012     565.303      97.207     
:lists.reverse/2                                                 10019     465.401      86.360     
Ecto.Type.adapter_load/3                                         30000     420.242     280.471     
Ecto.Repo.Assoc.query/4                                              1     249.023       0.006     
Enum.reduce/3                                                       10     155.262       0.071     
Enum."-reduce/3-lists^foldl/2-0-"/3                              10038     155.227     106.063     
:suspend                                                          1376     148.910       0.000     
DBConnection.decode/4                                                1     146.815       0.015     
DBConnection.Query.decode/3                                          1     146.787       0.011     
DBConnection.Query.Tds.Query.decode/3                                1     146.764       0.016     
DBConnection.Query.Tds.Query.do_decode/3                         10001     146.728     101.627     
Ecto.Type.of_base_type?/2                                        30000     130.516     127.449     
anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3             10000     103.104      55.883     
anonymous fn/2 in Tds.Messages.parse/3                           10004      46.381      43.677     
Ecto.Repo.Queryable.preprocess/4                                 10000      42.509      42.239     
anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3          10000      41.410      40.517     
Tds.Protocol.msg_recv/1                                              3      13.223       0.088     
Tds.Protocol.msg_recv/2                                             67      10.900       1.201     
:gen_tcp.recv/2                                                     67      10.742       0.712     
:inet_tcp.recv/2                                                    67       9.057       0.372     
:prim_inet.recv/2                                                   67       8.685       0.362     
:prim_inet.recv0/3                                                  67       8.323       0.787     
DBConnection.log/4                                                   1       4.722       0.005     
DBConnection.log/5                                                   1       4.717       0.021     
DBConnection.log/2                                                   1       4.576       0.007     
anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                       1       4.569       0.005     
Ecto.Adapters.SQL.log/4                                              1       4.564       0.071     
Logger.__do_log__/4                                                  2       4.235       0.021     
:prim_inet.async_recv/3                                             67       3.590       0.927     
DBConnection.run_prepare/4                                           1       3.275       0.010     
DBConnection.prepare/4                                               1       3.225       0.018     
Tds.Protocol.handle_prepare/3                                        1       3.124       0.028     
Tds.Protocol.send_prepare/3                                          1       2.963       0.013     
:prim_inet.ctl_cmd/3                                                70       2.475       0.629     
:ets.update_element/3                                                4       2.470       2.470     
:logger.macro_log/4                                                  1       2.304       0.006     
:logger.log_allowed/4                                                1       2.298       0.039     
:logger.do_log_allowed/5                                             1       2.085       0.007     
:logger_backend.log_allowed/3                                        1       2.078       0.022     
:logger_backend.call_handlers/3                                      3       1.993       0.056     
anonymous fn/7 in Ecto.Adapters.SQL.log/4                            1       1.905       0.006     
Ecto.Adapters.SQL.log_iodata/7                                       1       1.899       0.045     
:erlang.port_control/3                                              70       1.846       0.664     
Tds.Protocol.handle_close/3                                          1       1.732       0.011     
Tds.Protocol.send_close/3                                            1       1.702       0.013     
Logger.Handler.log/2                                                 1       1.664       0.044     
Logger.Handler.truncate/2                                            1       1.248       0.011     
Logger.Utils.truncate/2                                              1       1.237       0.008     
Logger.Utils.truncate_n/2                                           77       1.229       0.306     
Logger.Utils.truncate_n_list/3                                      88       1.224       0.780     
:erts_internal.port_control/3                                       70       1.182       1.182     
Tds.Protocol.next_tds_pkg/2                                        135       1.120       0.721     
Tds.Messages.encode_msg/2                                            3       1.119       0.017     
Tds.Messages.encode/2                                                3       1.102       0.049     
Ecto.Query.Planner.query/5                                           1       1.034       0.017     
:inet_db.lookup_socket/1                                            70       1.014       0.634     
Ecto.Query.Planner.plan/3                                            1       0.971       0.035     
Tds.Tokens.decode_colmetadata/2                                      2       0.947       0.018     
Tds.Tokens.decode_columns/2                                          2       0.929       0.010     
Tds.Tokens.decode_columns/3                                          8       0.919       0.081     
Tds.Messages.encode_rpc/2                                            2       0.911       0.018     
Tds.Messages.encode_rpc_params/2                                     6       0.893       0.052     
Tds.Messages.encode_rpc_param/1                                      4       0.841       0.108     
Tds.Tokens.decode_column/1                                           6       0.813       0.090     
Kernel.inspect/2                                                     2       0.797       0.057     
DBConnection.checkin/1                                               1       0.797       0.010     
Ecto.Query.Planner.plan_cache/3                                      1       0.795       0.014     
Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.789       0.037     
DBConnection.Holder.checkin/1                                        1       0.787       0.014     
Ecto.Query.Planner.traverse_cache/4                                  1       0.777       0.013     
DBConnection.Holder.done/4                                           1       0.765       0.028     
Application.get_env/3                                               16       0.724       0.194     
Ecto.Query.Planner.traverse_exprs/4                                  1       0.709       0.006     
Tds.Protocol.next_tds_pkg/4                                         71       0.677       0.399     
Tds.Encoding.UCS2.from_string/1                                      9       0.641       0.048     
Ecto.Adapters.SQL.log_ok_source/1                                    1       0.638       0.011     
Kernel.inspect/1                                                     1       0.627       0.005     
Tds.Protocol.setopts/2                                               3       0.611       0.019     
Tds.Utils.encode_chars/2                                             9       0.593       0.097     
:inet.setopts/2                                                      3       0.592       0.057     
Inspect.Algebra.to_doc/2                                             2       0.574       0.011     
Enum.reduce_while/3                                                  3       0.567       0.034     
Inspect.inspect/2                                                    2       0.563       0.020     
anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4               13       0.562       0.134     
Enumerable.reduce/3                                                  3       0.533       0.038     
Exception.format_mfa/3                                               1       0.515       0.029     
:prim_inet.setopts/2                                                 3       0.495       0.047     
Inspect.BitString.inspect/2                                          1       0.494       0.024     
Tds.Encoding.UCS2.to_string/1                                        7       0.470       0.038     
:application.get_env/3                                              16       0.467       0.142     
Tds.Tokens.decode_column_name/1                                      6       0.462       0.058     
Enumerable.List.reduce/3                                             6       0.454       0.046     
Macro.inspect_atom/2                                                 2       0.443       0.031     
Tds.Utils.decode_chars/2                                             7       0.432       0.074     
anonymous fn/4 in Tds.Protocol.msg_send/2                            3       0.408       0.032     
DBConnection.checkout/3                                              1       0.400       0.047     
anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4               13       0.396       0.111     
:erlang.port_get_data/1                                             70       0.380       0.314     
:gen_tcp.send/2                                                      3       0.376       0.039     
Macro.inner_classify/1                                               2       0.373       0.084     
:prim_inet.encode_opt_val/1                                          3       0.363       0.030     
:prim_inet.enc_opt_val/2                                             6       0.333       0.029     
:application.get_env/2                                              16       0.325       0.090     
:prim_inet.enc_opt_val/4                                             3       0.315       0.081     
Tds.Types.decode_info/1                                              7       0.301       0.175     
DBConnection.ConnectionPool.checkout/3                               1       0.301       0.006     
:inet_tcp.send/2                                                     3       0.296       0.015     
DBConnection.Holder.checkout/3                                       1       0.295       0.026     
Ecto.Query.Planner.merge_cache/6                                    13       0.285       0.126     
:prim_inet.send/3                                                    3       0.281       0.032     
:prim_inet.enc_time/1                                               67       0.273       0.273     
Ecto.Adapters.SQL.log_time/4                                         4       0.248       0.056     
Code.Identifier.escape/3                                             1       0.248       0.005     
Code.Identifier.escape/4                                             1       0.243       0.005     
Tds.Types.encode_data_type/1                                         4       0.238       0.023     
Code.Identifier.escape/5                                            12       0.238       0.156     
:application_controller.get_env/2                                   16       0.235       0.146     
:erlang.port_command/3                                               3       0.231       0.030     
Keyword.get/3                                                       18       0.229       0.154     
:erts_internal.port_command/3                                        3       0.201       0.201     
Logger.Utils.timestamp/2                                             1       0.184       0.009     
DBConnection.Holder.checkout/5                                       1       0.180       0.011     
:calendar.system_time_to_local_time/2                                1       0.175       0.014     
Macro.classify_atom/1                                                1       0.175       0.010     
:lists.reverse/1                                                    14       0.168       0.116     
String.Tokenizer.tokenize/1                                          2       0.167       0.020     
DBConnection.Holder.checkout_call/5                                  1       0.165       0.038     
Tds.Types.encode_data/3                                              4       0.163       0.033     
:ets.lookup/2                                                       24       0.154       0.154     
String.printable?/2                                                  1       0.154       0.004     
String.recur_printable?/2                                           12       0.150       0.107     
Tds.Types.encode_string_type/1                                       2       0.149       0.019     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.148       0.030     
Access.get/2                                                         8       0.147       0.039     
Keyword.put/3                                                        4       0.141       0.044     
System.convert_time_unit/3                                           4       0.138       0.055     
:logger_backend.apply_filters/4                                      3       0.133       0.027     
Tds.Protocol.message/3                                               3       0.132       0.063     
Tds.Tokens.decode_returnvalue/2                                      1       0.131       0.019     
:calendar.system_time_to_universal_time/2                            1       0.124       0.010     
:erlang.iolist_to_binary/1                                           8       0.122       0.091     
:logger_config.get/3                                                 2       0.120       0.039     
:lists.keyfind/3                                                    28       0.116       0.116     
String.Chars.to_string/1                                             3       0.115       0.033     
DBConnection.LogEntry.new/5                                          1       0.112       0.008     
:calendar.system_time_to_datetime/1                                  1       0.110       0.005     
Ecto.Adapters.SQL.last_non_ecto/3                                   19       0.109       0.109     
Keyword.get/2                                                        6       0.108       0.032     
Access.get/3                                                         8       0.108       0.076     
:logger_backend.do_apply_filters/4                                   6       0.106       0.045     
:calendar.gregorian_seconds_to_datetime/1                            1       0.105       0.012     
Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.105       0.023     
String.Tokenizer.continue/6                                         21       0.104       0.104     
DBConnection.LogEntry.parse_times/2                                  1       0.104       0.014     
:logger.add_default_metadata/1                                       1       0.103       0.006     
:logger.add_default_metadata/2                                       4       0.097       0.057     
Inspect.Opts.new/1                                                   2       0.093       0.021     
:prim_inet.type_value/3                                              3       0.090       0.018     
:calendar.gregorian_days_to_date/1                                   1       0.089       0.015     
:prim_inet.enc_value/3                                               3       0.088       0.015     
Tds.Parameter.prepared_params/1                                      1       0.085       0.016     
Tds.Messages.transform/2                                             1       0.083       0.007     
Keyword.delete_key/2                                                10       0.081       0.081     
:logger_config.get/2                                                 3       0.080       0.042     
Tds.Messages.transform/3                                             4       0.076       0.035     
Excoding.encode/2                                                    9       0.075       0.075     
:prim_inet.enc_value_default/3                                       3       0.073       0.016     
:prim_inet.type_value_default/3                                      3       0.072       0.016     
Tds.Messages.encode_packets/2                                        3       0.072       0.016     
Ecto.Query.Planner.plan_sources/2                                    1       0.070       0.035     
:maps.without/2                                                      1       0.067       0.006     
Tds.Types.encode_integer_type/1                                      2       0.066       0.030     
Application.maybe_warn_on_app_env_key/2                             16       0.063       0.063     
:lists.foldl/3                                                       1       0.061       0.012     
Tds.Utils.use_elixir_calendar_types/1                                3       0.061       0.018     
:erlang.atom_to_binary/1                                             4       0.059       0.038     
Ecto.Query.Planner.cast_and_merge_params/5                           3       0.059       0.016     
:prim_inet.enc_value_1/3                                             3       0.057       0.019     
Process.put/2                                                        4       0.057       0.037     
IO.ANSI.light_black/0                                                1       0.057       0.011     
:prim_inet.type_value_1/3                                            3       0.056       0.016     
Tds.Messages.encode_packets/3                                        3       0.056       0.038     
:erlang.convert_time_unit/3                                          5       0.055       0.040     
Excoding.decode/2                                                    7       0.055       0.055     
Enum.map_join/3                                                      1       0.055       0.016     
Ecto.Query.Planner.finalize_cache/3                                  1       0.055       0.033     
:io_lib_format.fwrite_g/1                                            4       0.054       0.035     
Inspect.Algebra.color/3                                              2       0.054       0.017     
Ecto.Repo.Registry.lookup/1                                          2       0.054       0.020     
Macro.operator?/2                                                    4       0.052       0.035     
DBConnection.Query.impl_for!/1                                       4       0.051       0.032     
DBConnection.Holder.abs_timeout/2                                    1       0.051       0.015     
:calendar.day_to_year/1                                              1       0.050       0.016     
Kernel.struct/2                                                      2       0.047       0.011     
Inspect.Algebra.format/2                                             2       0.046       0.010     
:lists.foldl_1/3                                                     4       0.045       0.033     
IO.ANSI.reset/0                                                      1       0.045       0.010     
Logger.__should_log__/2                                              1       0.044       0.015     
DBConnection.event/2                                                 3       0.044       0.028     
String.Tokenizer.validate/2                                          2       0.043       0.018     
String.decrement/1                                                  11       0.043       0.043     
Ecto.Query.Planner.query_with_cache/8                                1       0.042       0.015     
Code.Identifier.escape_char/1                                       11       0.042       0.042     
Logger.Handler.threshold/1                                           1       0.041       0.013     
Enumerable.impl_for!/1                                               3       0.041       0.029     
:prim_inet.type_value_2/2                                            3       0.040       0.028     
:logger.default/1                                                    3       0.040       0.019     
:inet."-setopts/2-lc$^0/1-0-"/1                                      6       0.040       0.040     
anonymous fn/2 in Tds.Messages.parse/3                               5       0.040       0.032     
DBConnection.describe/4                                              1       0.040       0.010     
Code.Identifier.escape_map/1                                        11       0.040       0.040     
String.Chars.impl_for!/1                                             3       0.039       0.027     
:prim_inet.enc_value_2/2                                             3       0.038       0.027     
:logger_filters.domain/2                                             1       0.038       0.012     
:erlang.universaltime_to_localtime/1                                 1       0.037       0.037     
:elixir_config.identifier_tokenizer/0                                2       0.037       0.019     
System.normalize_time_unit/1                                         9       0.037       0.037     
Map.get/2                                                            4       0.037       0.022     
DBConnection.parse/3                                                 1       0.037       0.009     
DBConnection.encode/5                                                1       0.037       0.009     
:telemetry.execute/3                                                 1       0.036       0.011     
Kernel.struct/3                                                      2       0.036       0.009     
Inspect.Algebra.format/3                                             6       0.036       0.036     
:persistent_term.get/2                                               7       0.035       0.035     
:erlang.monotonic_time/0                                             6       0.035       0.035     
Enum.map_intersperse/3                                               1       0.035       0.029     
Ecto.Adapters.SQL.log_measurements/3                                 4       0.034       0.020     
:prim_inet.type_opt/2                                                3       0.032       0.017     
Logger.Handler.form_fa/2                                             1       0.032       0.015     
Inspect.List.inspect/2                                               1       0.031       0.005     
String.Chars.Integer.to_string/1                                     2       0.030       0.020     
Logger.Handler.notify/2                                              1       0.030       0.006     
Ecto.Query.Planner.plan_wheres/2                                     1       0.030       0.012     
DBConnection.Query.describe/2                                        1       0.030       0.012     
Code.Identifier.extract_anonymous_fun_parent/1                       1       0.030       0.013     
Tds.Tokens.decode_doneproc/2                                         2       0.029       0.020     
Process.get/2                                                        6       0.029       0.029     
Tds.Types.to_atom/1                                                  7       0.028       0.028     
Ecto.Queryable.to_query/1                                            1       0.028       0.011     
DBConnection.Query.parse/2                                           1       0.028       0.012     
DBConnection.Query.encode/3                                          1       0.028       0.010     
DBConnection.LogEntry.parse_time/2                                   5       0.028       0.025     
DBConnection.meter/1                                                 1       0.027       0.009     
:calendar.dty/5                                                      1       0.026       0.013     
System.monotonic_time/1                                              1       0.026       0.015     
List.to_string/1                                                     1       0.026       0.011     
GenServer.whereis/1                                                  2       0.026       0.010     
:logger.allow/2                                                      1       0.025       0.006     
Inspect.Opts.default_inspect_fun/0                                   2       0.025       0.016     
:maps.get/3                                                          6       0.024       0.024     
:gen_event.notify/2                                                  1       0.024       0.005     
:calendar.year_day_to_date/2                                         1       0.024       0.013     
:prim_inet.enum_val/2                                                6       0.023       0.023     
Ecto.Query.Planner.attach_prefix/2                                   1       0.023       0.011     
:erlang.integer_to_binary/1                                          5       0.022       0.022     
:erlang.++/2                                                         5       0.022       0.022     
Ecto.Query.Planner.query_lookup/6                                    1       0.022       0.009     
:logger_filters.filter_domain/4                                      1       0.021       0.006     
:logger_config.table_key/1                                           5       0.021       0.021     
:erlang.setelement/3                                                 5       0.021       0.021     
:erlang.atom_to_binary/2                                             4       0.021       0.021     
DBConnection.Holder.start_deadline/5                                 1       0.021       0.010     
DBConnection.Holder.cancel_deadline/1                                1       0.021       0.010     
:maps.remove/2                                                       5       0.020       0.020     
:erlang.put/2                                                        4       0.020       0.020     
:erlang.process_info/2                                               1       0.020       0.020     
List.first/1                                                         2       0.020       0.011     
Enum.find/3                                                          1       0.020       0.005     
:maps.to_list/1                                                      1       0.019       0.011     
:maps.merge/2                                                        4       0.019       0.019     
:logger_config.allow/2                                               1       0.019       0.011     
:gen_event.send/2                                                    1       0.019       0.019     
:erlang.float_to_list/2                                              4       0.019       0.019     
Tds.Tokens.decode_done/2                                             4       0.019       0.019     
Map.get/3                                                            5       0.019       0.019     
Logger.Filter.process_level/2                                        1       0.019       0.009     
Ecto.Query.Planner.plan_combinations/2                               1       0.019       0.009     
DBConnection.Query.impl_for/1                                        4       0.019       0.019     
:prim_inet.send_recv_reply/2                                         3       0.018       0.018     
Tds.Parameter.option_flags/1                                         4       0.018       0.018     
Tds.Messages.encode_header/4                                         3       0.018       0.018     
Inspect.Algebra.group/1                                              2       0.018       0.011     
Inspect.impl_for!/1                                                  2       0.018       0.010     
Ecto.Query.Planner.prepend_if/3                                      4       0.018       0.018     
Ecto.Adapters.Tds.Connection.prepare_params/1                        1       0.018       0.009     
Ecto.Adapters.SQL.get_conn_or_pool/1                                 1       0.018       0.009     
:calendar.is_leap_year/1                                             2       0.017       0.009     
DBConnection.Holder.checkout_result/3                                1       0.017       0.010     
:telemetry_handler_table.list_for_event/1                            1       0.016       0.008     
:logger.timestamp/0                                                  1       0.016       0.010     
:logger.tid/0                                                        1       0.016       0.009     
:lists.keymember/3                                                   4       0.016       0.016     
Process.whereis/1                                                    1       0.016       0.011     
Process.delete/1                                                     1       0.016       0.011     
:unicode.characters_to_binary/1                                      1       0.015       0.008     
:prim_inet.type_opt_1/1                                              3       0.015       0.015     
:logger_filters.is_prefix/3                                          1       0.015       0.011     
:erts_internal.time_unit/0                                           4       0.015       0.015     
Tds.Tokens.decode_doneinproc/2                                       1       0.015       0.010     
Enum.find_list/3                                                     1       0.015       0.010     
:logger.proc_meta/0                                                  1       0.014       0.009     
:counters.get/2                                                      1       0.014       0.011     
:counters.add/3                                                      1       0.014       0.009     
Tds.Protocol.mark_ready/1                                            3       0.014       0.014     
SlowGoing.Platform.FloatsTest.__schema__/1                           3       0.014       0.014     
Map.new/1                                                            1       0.014       0.008     
:prim_inet.enc_opt/1                                                 3       0.013       0.013     
:erlang.send/2                                                       1       0.013       0.013     
String.Chars.Tds.Query.to_string/1                                   1       0.013       0.009     
Keyword.put_new/3                                                    1       0.013       0.008     
Exception.format_arity/1                                             1       0.013       0.009     
Ecto.Queryable.impl_for!/1                                           1       0.013       0.009     
Ecto.Query.Planner.source_cache/2                                    1       0.013       0.009     
:logger_config.less_or_equal_level/2                                 3       0.012       0.012     
:ets.lookup_element/3                                                1       0.012       0.012     
:calendar.dy/1                                                       3       0.012       0.012     
Tds.Types.int_type_size/1                                            3       0.012       0.012     
String.Chars.impl_for/1                                              3       0.012       0.012     
Keyword.fetch/2                                                      1       0.012       0.008     
Enumerable.impl_for/1                                                3       0.012       0.012     
Ecto.Query.Planner.plan_assocs/1                                     1       0.012       0.008     
Ecto.Query.Planner.merge_cache/3                                     3       0.012       0.012     
Ecto.Adapters.SQL.log_stacktrace_info/1                              1       0.012       0.008     
:ets.give_away/3                                                     1       0.011       0.011     
:erlang.start_timer/4                                                1       0.011       0.011     
:erlang.cancel_timer/2                                               1       0.011       0.011     
Ecto.Query.Planner.plan_from/2                                       1       0.011       0.006     
:erlang.atom_to_list/1                                               2       0.010       0.010     
Tds.Tokens.decode_returnstatus/2                                     2       0.010       0.010     
Logger.get_process_level/1                                           1       0.010       0.006     
:lists.foreach/2                                                     1       0.009       0.005     
Tds.Parameter.name/2                                                 1       0.009       0.005     
Process.get/1                                                        1       0.009       0.005     
List.wrap/1                                                          2       0.009       0.009     
List.first/2                                                         2       0.009       0.009     
Ecto.Query.Planner.plan_joins/4                                      1       0.009       0.005     
Code.Identifier.binary_op/1                                          2       0.009       0.009     
:calendar.is_leap_year1/1                                            2       0.008       0.008     
SlowGoing.Repo.prepare_opts/2                                        1       0.008       0.005     
Macro.valid_alias?/1                                                 2       0.008       0.008     
Inspect.impl_for/1                                                   2       0.008       0.008     
DBConnection.past_event/3                                            2       0.008       0.008     
Code.Identifier.unary_op/1                                           2       0.008       0.008     
:unicode.characters_to_binary/2                                      1       0.007       0.007     
:ets.whereis/1                                                       1       0.007       0.007     
Inspect.Algebra.group/2                                              2       0.007       0.007     
Ecto.Query.Planner.expr_to_cache/1                                   2       0.007       0.007     
:os.system_time/1                                                    1       0.006       0.006     
:maps.from_list/1                                                    1       0.006       0.006     
:erlang.monotonic_time/1                                             1       0.006       0.006     
:erlang.monitor/2                                                    1       0.006       0.006     
:erlang.min/2                                                        1       0.006       0.006     
:erlang.demonitor/2                                                  1       0.006       0.006     
Enum.map_intersperse_list/3                                          1       0.006       0.006     
:logger_filters.on_match/2                                           1       0.005       0.005     
:logger.get_process_metadata/0                                       1       0.005       0.005     
:erlang.whereis/1                                                    1       0.005       0.005     
:erlang.group_leader/0                                               1       0.005       0.005     
:erlang.erase/1                                                      1       0.005       0.005     
:atomics.add/3                                                       1       0.005       0.005     
anonymous fn/1 in Tds.Protocol.message/3                             1       0.005       0.005     
Map.get_lazy/3                                                       1       0.005       0.005     
Logger.add_elixir_domain/1                                           1       0.005       0.005     
Ecto.Query.Planner.plan_source/3                                     1       0.005       0.005     
Ecto.Query.Planner.plan_select/2                                     1       0.005       0.005     
Ecto.Query.Planner.plan_ctes/2                                       1       0.005       0.005     
Ecto.Query.Planner.build_meta/2                                      1       0.005       0.005     
Ecto.Adapters.SQL.put_source/2                                       1       0.005       0.005     
DBConnection.Query.Tds.Query.encode/3                                1       0.005       0.005     
:maps.to_list_internal/1                                             1       0.004       0.004     
:lists.prefix/2                                                      1       0.004       0.004     
:lists.foreach_1/2                                                   1       0.004       0.004     
:erts_internal.map_next/3                                            1       0.004       0.004     
:erlang.make_ref/0                                                   1       0.004       0.004     
:erlang.list_to_tuple/1                                              1       0.004       0.004     
:calendar.seconds_to_time/1                                          1       0.004       0.004     
Tds.Parameter.do_name/3                                              1       0.004       0.004     
Logger.Handler.erlang_level_to_elixir_level/1                        1       0.004       0.004     
Logger.Handler.elixir_level_to_erlang_level/1                        1       0.004       0.004     
Logger.Filter.silence_logger_exit/2                                  1       0.004       0.004     
anonymous fn/2 in Kernel.struct/2                                    1       0.004       0.004     
Enum.unzip/1                                                         1       0.004       0.004     
Ecto.Repo.Queryable.preprocessor/3                                   1       0.004       0.004     
Ecto.Queryable.Ecto.Query.to_query/1                                 1       0.004       0.004     
Ecto.Queryable.impl_for/1                                            1       0.004       0.004     
Ecto.Query.Planner.plan_joins/8                                      1       0.004       0.004     
Ecto.Query.Planner.plan_assocs/3                                     1       0.004       0.004     
Ecto.Adapters.SQL.with_log/3                                         1       0.004       0.004     
Ecto.Adapters.SQL.sql_color/1                                        1       0.004       0.004     
Ecto.Adapters.SQL.log_ok_error/1                                     1       0.004       0.004     
Ecto.Adapters.SQL.key/1                                              1       0.004       0.004     
DBConnection.Query.Tds.Query.parse/2                                 1       0.004       0.004     
DBConnection.Query.Tds.Query.describe/2                              1       0.004       0.004     
DBConnection.log_result/1                                            1       0.004       0.004     
DBConnection.handle_common_result/3                                  1       0.004       0.004     
DBConnection.entry_result/1                                          1       0.004       0.004     
:erlang.max/2                                                        1       0.003       0.003     
:calendar.year_day_to_date2/2                                        1       0.003       0.003     
:atomics.get/2                                                       1       0.003       0.003     
SlowGoing.Repo.prepare_query/3                                       1       0.003       0.003     
SlowGoing.Repo.default_options/1                                     1       0.003       0.003     
Logger.Handler.do_log/4                                              1       0.003       0.003     
Ecto.Repo.Queryable.postprocessor/4                                  1       0.003       0.003     
Ecto.Query.Planner.ensure_select/2                                   1       0.003       0.003     
:undefined                                                           0       0.000       0.000     
```