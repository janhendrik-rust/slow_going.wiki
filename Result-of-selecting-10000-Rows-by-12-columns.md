When I profile the following Ecto query:
 ``` elxir
from(f in FloatsTest, select [f.float_one,f.float_two,f.float_three,f.float_four,f.float_five,f.float_six,f.float_seven,f.float_eight,f.float_nine,f.int_one,f.int_two,f.int_three], limit: 10000) |> Repo.all()
```

I get the following results:

```

                                                                  CNT    ACC (ms)    OWN (ms)     
Total                                                          1322773   52977.343   51457.080     
:fprof.apply_start_stop/4                                            0   52977.343       0.036     
anonymous fn/0 in :elixir_compiler_1.__FILE__/1                      1   52977.307       0.011     
SlowGoing.Run.fetch_all/0                                            1   52977.296       0.029     
SlowGoing.Repo.all/1                                                 1   52977.256       0.004     
SlowGoing.Repo.all/2                                                 1   52977.252       0.023     
Ecto.Repo.Queryable.all/3                                            1   52977.049       0.022     
Ecto.Repo.Queryable.execute/4                                        1   52976.993       0.057     
Ecto.Adapters.Tds.execute/5                                          1   47053.187       0.007     
Ecto.Adapters.SQL.execute/6                                          1   47053.180       0.016     
Ecto.Adapters.SQL.execute!/5                                         1   47053.159       0.012     
Ecto.Adapters.SQL.sql_call/5                                         1   47053.147       0.030     
Ecto.Adapters.Tds.Connection.execute/4                               1   47053.085       0.028     
DBConnection.prepare_execute/4                                       1   47052.907       0.021     
DBConnection.parsed_prepare_execute/5                                1   47046.775       0.014     
DBConnection.run/6                                                   1   46895.986       0.020     
DBConnection.run_prepare_execute/5                                   1   46895.485       0.016     
DBConnection.Holder.handle/4                                         2   46895.321       0.013     
DBConnection.Holder.handle_or_cleanup/5                              2   46895.308       0.036     
DBConnection.Holder.holder_apply/4                                   2   46895.248       0.041     
Tds.Protocol.msg_send/2                                              3   46894.854       0.122     
DBConnection.run_execute/5                                           1   46890.259       0.014     
Tds.Protocol.handle_execute/4                                        1   46890.163       0.039     
Tds.Protocol.send_query/2                                            1   46889.206       0.010     
Tds.Protocol.decode/2                                                2   46870.585       0.036     
Tds.Messages.parse/3                                                 2   46870.453       0.048     
Tds.Tokens.decode_tokens/1                                           2   46715.996       0.010     
Tds.Tokens.decode_tokens/2                                       10009   46715.986     157.969     
Tds.Tokens.decode_row/2                                          10000   46551.343      90.867     
Tds.Tokens.decode_row_columns/2                                  10000   46458.639      54.273     
Tds.Tokens.decode_row_columns/3                                 130000   46403.798    1857.341     
Tds.Tokens.decode_row_column/2                                  120000   43247.636     717.061     
Tds.Types.decode_data/2                                         120001   42486.278   30996.609     
:garbage_collect                                                 68406   10206.122   10206.122     
:lists.member/2                                                  90079    8701.587    1029.836     
Enum.map/2                                                           5    5922.734       0.032     
Enum."-map/2-lists^map/1-0-"/2                                   20005    5922.702     287.541     
Ecto.Repo.Preloader.query/6                                          1    5685.277       0.010     
anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4            10000    5532.761      92.117     
Ecto.Repo.Queryable.process/4                                   130000    5438.703    1159.499     
Ecto.Repo.Queryable.process_args/4                               10000    5381.206      56.798     
Enum.map_reduce/3                                                10007    5323.765      56.391     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                      130007    5266.946    1753.240     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4            120000    3471.793     672.895     
Ecto.Type.adapter_load/3                                        120000    1663.026    1108.097     
:suspend                                                         10812    1520.263       0.000     
Enum.reverse/1                                                   10010    1252.745     105.045     
:lists.reverse/2                                                 10019    1142.267     128.622     
Ecto.Type.of_base_type?/2                                       120000     514.021     505.688     
Ecto.Repo.Assoc.query/4                                              1     237.447       0.007     
Enum.reduce/3                                                        9     155.168       0.056     
Enum."-reduce/3-lists^foldl/2-0-"/3                              10035     155.134     106.856     
DBConnection.decode/4                                                1     150.775       0.016     
DBConnection.Query.decode/3                                          1     150.743       0.011     
DBConnection.Query.Tds.Query.decode/3                                1     150.718       0.019     
DBConnection.Query.Tds.Query.do_decode/3                         10001     150.680     102.344     
anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3             10000      95.536      53.035     
anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3          10000      46.726      40.455     
anonymous fn/2 in Tds.Messages.parse/3                           10002      45.736      44.056     
Ecto.Repo.Queryable.preprocess/4                                 10000      40.233      40.233     
Tds.Protocol.msg_recv/1                                              2      20.777       0.045     
Tds.Protocol.msg_recv/2                                            102      18.742       2.853     
:gen_tcp.recv/2                                                    102      14.366       1.225     
:inet_tcp.recv/2                                                   102      11.560       0.580     
:prim_inet.recv/2                                                  102      10.980       0.566     
:prim_inet.recv0/3                                                 102      10.414       1.052     
:prim_inet.async_recv/3                                            102       7.556       1.456     
DBConnection.log/4                                                   1       6.048       0.006     
DBConnection.log/5                                                   1       6.042       0.025     
DBConnection.log/2                                                   1       5.884       0.007     
anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                       1       5.877       0.005     
Ecto.Adapters.SQL.log/4                                              1       5.872       0.073     
:prim_inet.ctl_cmd/3                                               105       5.778       0.989     
Logger.__do_log__/4                                                  2       5.512       0.025     
DBConnection.run_prepare/4                                           1       5.176       0.010     
DBConnection.prepare/4                                               1       5.129       0.017     
Tds.Protocol.handle_prepare/3                                        1       5.009       0.031     
Tds.Protocol.send_prepare/3                                          1       4.862       0.012     
:erlang.port_control/3                                             105       4.789       1.115     
Tds.Tokens.decode_colmetadata/2                                      2       3.875       0.020     
Tds.Tokens.decode_columns/2                                          2       3.855       0.012     
Tds.Tokens.decode_columns/3                                         26       3.843       0.304     
:erts_internal.port_control/3                                      105       3.666       3.454     
Tds.Tokens.decode_column/1                                          24       3.506       0.402     
Tds.Protocol.next_tds_pkg/2                                        339       3.436       2.047     
anonymous fn/7 in Ecto.Adapters.SQL.log/4                            1       2.744       0.006     
Ecto.Adapters.SQL.log_iodata/7                                       1       2.738       0.049     
:logger.macro_log/4                                                  1       2.737       0.007     
:logger.log_allowed/4                                                1       2.730       0.052     
Tds.Protocol.next_tds_pkg/4                                        239       2.725       1.389     
:logger.do_log_allowed/5                                             1       2.510       0.008     
:logger_backend.log_allowed/3                                        1       2.502       0.024     
:logger_backend.call_handlers/3                                      3       2.402       0.064     
Tds.Tokens.decode_column_name/1                                     24       2.105       0.296     
Logger.Handler.log/2                                                 1       2.036       0.050     
Tds.Encoding.UCS2.to_string/1                                       25       1.891       0.194     
Tds.Utils.decode_chars/2                                            25       1.697       0.310     
:inet_db.lookup_socket/1                                           105       1.625       1.017     
Application.get_env/3                                               34       1.583       0.383     
Logger.Handler.truncate/2                                            1       1.554       0.010     
Logger.Utils.truncate/2                                              1       1.544       0.010     
Logger.Utils.truncate_n/2                                           78       1.534       0.355     
Logger.Utils.truncate_n_list/3                                      89       1.527       1.009     
Kernel.inspect/2                                                     2       1.469       0.070     
Ecto.Adapters.SQL.log_ok_source/1                                    1       1.264       0.011     
Kernel.inspect/1                                                     1       1.253       0.005     
Inspect.Algebra.to_doc/2                                             2       1.204       0.014     
Inspect.inspect/2                                                    2       1.190       0.027     
Tds.Messages.encode_msg/2                                            3       1.114       0.018     
Inspect.BitString.inspect/2                                          1       1.105       0.025     
Tds.Messages.encode/2                                                3       1.096       0.056     
:application.get_env/3                                              34       1.061       0.309     
Tds.Types.decode_info/1                                             25       1.049       0.617     
Ecto.Query.Planner.query/5                                           1       0.989       0.016     
Ecto.Query.Planner.plan/3                                            1       0.913       0.037     
Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.910       0.043     
Tds.Messages.encode_rpc/2                                            2       0.905       0.022     
:erlang.iolist_to_binary/1                                           7       0.901       0.699     
Tds.Messages.encode_rpc_params/2                                     6       0.883       0.052     
Tds.Protocol.handle_close/3                                          1       0.852       0.011     
Tds.Messages.encode_rpc_param/1                                      4       0.831       0.104     
Tds.Protocol.send_close/3                                            1       0.821       0.013     
Tds.Protocol.setopts/2                                               3       0.786       0.020     
:inet.setopts/2                                                      3       0.766       0.040     
:application.get_env/2                                              34       0.752       0.189     
Ecto.Query.Planner.plan_cache/3                                      1       0.738       0.014     
String.printable?/2                                                  1       0.735       0.006     
String.recur_printable?/2                                           12       0.729       0.138     
Ecto.Query.Planner.traverse_cache/4                                  1       0.721       0.015     
:prim_inet.setopts/2                                                 3       0.686       0.048     
Ecto.Query.Planner.traverse_exprs/4                                  1       0.649       0.005     
Tds.Encoding.UCS2.from_string/1                                      9       0.625       0.050     
Exception.format_mfa/3                                               1       0.611       0.032     
:erlang.port_get_data/1                                            105       0.608       0.514     
Tds.Utils.encode_chars/2                                             9       0.575       0.097     
:application_controller.get_env/2                                   34       0.563       0.350     
:prim_inet.encode_opt_val/1                                          3       0.543       0.027     
Macro.inspect_atom/2                                                 2       0.537       0.033     
:prim_inet.enc_opt_val/2                                             6       0.516       0.027     
anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4               13       0.505       0.112     
:prim_inet.enc_opt_val/4                                             3       0.499       0.084     
Enum.reduce_while/3                                                  3       0.488       0.034     
Macro.inner_classify/1                                               2       0.464       0.104     
Enumerable.reduce/3                                                  3       0.454       0.037     
:prim_inet.enc_time/1                                              102       0.417       0.417     
DBConnection.checkout/3                                              1       0.416       0.045     
anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4               13       0.393       0.113     
Enumerable.List.reduce/3                                             6       0.378       0.044     
anonymous fn/4 in Tds.Protocol.msg_send/2                            3       0.334       0.033     
DBConnection.ConnectionPool.checkout/3                               1       0.318       0.005     
DBConnection.Holder.checkout/3                                       1       0.313       0.026     
Code.Identifier.escape/3                                             1       0.305       0.007     
Tds.Messages.transform/2                                             1       0.302       0.005     
:gen_tcp.send/2                                                      3       0.301       0.035     
Code.Identifier.escape/4                                             1       0.298       0.006     
Tds.Messages.transform/3                                            13       0.297       0.154     
:ets.lookup/2                                                       42       0.292       0.292     
Code.Identifier.escape/5                                            12       0.292       0.201     
Ecto.Adapters.SQL.log_time/4                                         4       0.289       0.066     
Ecto.Query.Planner.merge_cache/6                                    13       0.280       0.143     
Keyword.get/3                                                       18       0.249       0.171     
Tds.Types.encode_data_type/1                                         4       0.240       0.021     
:inet_tcp.send/2                                                     2       0.222       0.011     
Logger.Utils.timestamp/2                                             1       0.221       0.012     
:lists.reverse/1                                                    14       0.220       0.142     
String.Tokenizer.tokenize/1                                          2       0.217       0.026     
:prim_inet.send/3                                                    2       0.211       0.019     
:calendar.system_time_to_local_time/2                                1       0.209       0.017     
Macro.classify_atom/1                                                1       0.206       0.010     
DBConnection.Holder.checkout/5                                       1       0.201       0.011     
Excoding.decode/2                                                   25       0.195       0.195     
DBConnection.Holder.checkout_call/5                                  1       0.187       0.058     
Tds.Tokens.decode_returnvalue/2                                      1       0.181       0.043     
:erlang.port_command/3                                               2       0.180       0.021     
Tds.Types.encode_data/3                                              4       0.175       0.036     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.165       0.035     
System.convert_time_unit/3                                           4       0.161       0.072     
Keyword.put/3                                                        4       0.161       0.045     
:erts_internal.port_command/3                                        2       0.159       0.159     
:calendar.system_time_to_universal_time/2                            1       0.154       0.012     
Access.get/2                                                         8       0.150       0.041     
:logger_backend.apply_filters/4                                      3       0.149       0.032     
Tds.Types.encode_string_type/1                                       2       0.146       0.020     
Application.maybe_warn_on_app_env_key/2                             34       0.139       0.139     
:calendar.system_time_to_datetime/1                                  1       0.137       0.006     
Map.get/2                                                           13       0.135       0.076     
:logger_config.get/3                                                 2       0.133       0.048     
:calendar.gregorian_seconds_to_datetime/1                            1       0.131       0.018     
String.Chars.to_string/1                                             3       0.126       0.036     
String.Tokenizer.continue/6                                         21       0.123       0.123     
DBConnection.LogEntry.new/5                                          1       0.123       0.007     
:lists.keyfind/3                                                    28       0.119       0.119     
Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.118       0.028     
:logger_backend.do_apply_filters/4                                   6       0.117       0.052     
DBConnection.LogEntry.parse_times/2                                  1       0.116       0.017     
Ecto.Adapters.SQL.last_non_ecto/3                                   19       0.115       0.115     
Keyword.get/2                                                        6       0.114       0.034     
Inspect.Opts.new/1                                                   2       0.110       0.026     
:calendar.gregorian_days_to_date/1                                   1       0.109       0.017     
Access.get/3                                                         8       0.109       0.076     
Tds.Types.to_atom/1                                                 25       0.104       0.104     
Keyword.delete_key/2                                                10       0.099       0.099     
Tds.Protocol.message/3                                               2       0.096       0.045     
:logger.add_default_metadata/1                                       1       0.092       0.006     
:prim_inet.type_value/3                                              3       0.091       0.016     
:prim_inet.enc_value/3                                               3       0.091       0.017     
Excoding.encode/2                                                    9       0.087       0.087     
:logger_config.get/2                                                 3       0.086       0.050     
:logger.add_default_metadata/2                                       4       0.086       0.042     
:maps.without/2                                                      1       0.079       0.008     
:prim_inet.type_value_default/3                                      3       0.075       0.017     
:prim_inet.enc_value_default/3                                       3       0.074       0.015     
Tds.Types.encode_integer_type/1                                      2       0.073       0.035     
:lists.foldl/3                                                       1       0.071       0.013     
String.Tokenizer.validate/2                                          2       0.068       0.018     
Ecto.Query.Planner.plan_sources/2                                    1       0.068       0.035     
Inspect.Algebra.color/3                                              2       0.066       0.024     
Tds.Parameter.prepared_params/1                                      1       0.065       0.017     
Tds.Messages.encode_packets/2                                        3       0.065       0.016     
DBConnection.checkin/1                                               1       0.065       0.006     
Map.get/3                                                           14       0.064       0.064     
:io_lib_format.fwrite_g/1                                            4       0.062       0.041     
:calendar.day_to_year/1                                              1       0.061       0.019     
Macro.operator?/2                                                    4       0.060       0.042     
:prim_inet.enc_value_1/3                                             3       0.059       0.019     
:erlang.convert_time_unit/3                                          5       0.059       0.042     
:erlang.atom_to_binary/1                                             4       0.059       0.040     
Tds.Utils.use_elixir_calendar_types/1                                3       0.059       0.017     
DBConnection.Holder.checkin/1                                        1       0.059       0.012     
:prim_inet.type_value_1/3                                            3       0.058       0.017     
Process.put/2                                                        4       0.058       0.039     
IO.ANSI.light_black/0                                                1       0.058       0.011     
Ecto.Repo.Registry.lookup/1                                          2       0.058       0.023     
Ecto.Query.Planner.finalize_cache/3                                  1       0.057       0.031     
Ecto.Query.Planner.query_with_cache/8                                1       0.056       0.017     
Inspect.Algebra.format/2                                             2       0.055       0.012     
Kernel.struct/2                                                      2       0.054       0.013     
:lists.foldl_1/3                                                     4       0.053       0.039     
IO.ANSI.reset/0                                                      1       0.051       0.011     
DBConnection.Query.impl_for!/1                                       4       0.050       0.033     
DBConnection.Holder.abs_timeout/2                                    1       0.050       0.016     
:ets.update_element/3                                                4       0.049       0.049     
Tds.Messages.encode_packets/3                                        3       0.049       0.034     
Logger.__should_log__/2                                              1       0.048       0.016     
DBConnection.event/2                                                 3       0.048       0.032     
anonymous fn/2 in Tds.Messages.parse/3                               5       0.047       0.039     
String.decrement/1                                                  11       0.047       0.047     
Logger.Handler.threshold/1                                           1       0.046       0.016     
Code.Identifier.escape_map/1                                        11       0.046       0.046     
Code.Identifier.escape_char/1                                       11       0.045       0.045     
:logger.default/1                                                    3       0.044       0.022     
:elixir_config.identifier_tokenizer/0                                2       0.044       0.026     
String.Chars.impl_for!/1                                             3       0.043       0.028     
Inspect.Algebra.format/3                                             6       0.043       0.043     
Ecto.Query.Planner.cast_and_merge_params/5                           3       0.042       0.015     
:prim_inet.type_value_2/2                                            3       0.041       0.029     
Kernel.struct/3                                                      2       0.041       0.011     
:prim_inet.enc_value_2/2                                             3       0.040       0.029     
:inet."-setopts/2-lc$^0/1-0-"/1                                      6       0.040       0.040     
System.normalize_time_unit/1                                         9       0.040       0.040     
DBConnection.Holder.done/4                                           1       0.040       0.016     
Enumerable.impl_for!/1                                               3       0.039       0.028     
Ecto.Adapters.SQL.log_measurements/3                                 4       0.039       0.022     
:telemetry.execute/3                                                 1       0.038       0.012     
:logger_filters.domain/2                                             1       0.038       0.013     
:erlang.universaltime_to_localtime/1                                 1       0.038       0.038     
Inspect.List.inspect/2                                               1       0.038       0.005     
DBConnection.describe/4                                              1       0.037       0.010     
DBConnection.parse/3                                                 1       0.036       0.010     
:erlang.monotonic_time/0                                             6       0.035       0.035     
Logger.Handler.form_fa/2                                             1       0.035       0.017     
:persistent_term.get/2                                               7       0.034       0.034     
Ecto.Query.Planner.query_lookup/6                                    1       0.034       0.009     
DBConnection.encode/5                                                1       0.034       0.007     
Logger.Handler.notify/2                                              1       0.033       0.007     
:erlang.process_info/2                                               1       0.032       0.032     
:calendar.dty/5                                                      1       0.032       0.017     
String.Chars.Integer.to_string/1                                     2       0.032       0.023     
Enum.map_join/3                                                      1       0.032       0.017     
DBConnection.LogEntry.parse_time/2                                   5       0.032       0.028     
:calendar.year_day_to_date/2                                         1       0.031       0.016     
Inspect.Opts.default_inspect_fun/0                                   2       0.030       0.020     
Ecto.Queryable.to_query/1                                            1       0.030       0.013     
:prim_inet.type_opt/2                                                3       0.029       0.017     
Ecto.Query.Planner.plan_wheres/2                                     1       0.029       0.013     
:logger.allow/2                                                      1       0.028       0.006     
List.to_string/1                                                     1       0.028       0.011     
DBConnection.Query.encode/3                                          1       0.027       0.011     
DBConnection.Query.describe/2                                        1       0.027       0.011     
DBConnection.meter/1                                                 1       0.027       0.009     
Code.Identifier.extract_anonymous_fun_parent/1                       1       0.027       0.012     
:maps.get/3                                                          6       0.026       0.026     
:gen_event.notify/2                                                  1       0.026       0.007     
GenServer.whereis/1                                                  2       0.026       0.009     
DBConnection.Query.parse/2                                           1       0.026       0.010     
:maps.remove/2                                                       5       0.025       0.025     
System.monotonic_time/1                                              1       0.025       0.015     
:prim_inet.enum_val/2                                                6       0.023       0.023     
:erlang.++/2                                                         5       0.023       0.023     
Logger.Filter.process_level/2                                        1       0.023       0.011     
Ecto.Query.Planner.attach_prefix/2                                   1       0.023       0.011     
:logger_config.allow/2                                               1       0.022       0.013     
Process.get/2                                                        5       0.022       0.022     
Inspect.Algebra.group/1                                              2       0.022       0.013     
Enum.find/3                                                          1       0.022       0.006     
:maps.to_list/1                                                      1       0.021       0.012     
:logger_config.table_key/1                                           5       0.021       0.021     
:erlang.integer_to_binary/1                                          5       0.021       0.021     
:erlang.float_to_list/2                                              4       0.021       0.021     
:calendar.is_leap_year/1                                             2       0.021       0.013     
:maps.merge/2                                                        4       0.020       0.020     
:logger_filters.filter_domain/4                                      1       0.020       0.006     
Inspect.impl_for!/1                                                  2       0.020       0.011     
Ecto.Query.Planner.prepend_if/3                                      4       0.020       0.020     
Ecto.Query.Planner.plan_combinations/2                               1       0.020       0.009     
Ecto.Adapters.SQL.get_conn_or_pool/1                                 1       0.020       0.012     
DBConnection.Holder.start_deadline/5                                 1       0.020       0.009     
:gen_event.send/2                                                    1       0.019       0.019     
:erlang.put/2                                                        4       0.019       0.019     
:erlang.atom_to_binary/2                                             4       0.019       0.019     
Ecto.Adapters.Tds.Connection.prepare_params/1                        1       0.019       0.010     
DBConnection.Holder.cancel_deadline/1                                1       0.019       0.011     
Tds.Tokens.decode_doneinproc/2                                       1       0.018       0.012     
Tds.Parameter.option_flags/1                                         4       0.018       0.018     
DBConnection.Holder.checkout_result/3                                1       0.018       0.010     
:unicode.characters_to_binary/1                                      1       0.017       0.011     
:telemetry_handler_table.list_for_event/1                            1       0.017       0.009     
:logger.timestamp/0                                                  1       0.017       0.011     
:logger.tid/0                                                        1       0.017       0.011     
:lists.keymember/3                                                   4       0.017       0.017     
:erts_internal.time_unit/0                                           4       0.017       0.017     
Process.whereis/1                                                    1       0.017       0.011     
Map.new/1                                                            1       0.017       0.011     
DBConnection.Query.impl_for/1                                        4       0.017       0.017     
Tds.Tokens.decode_doneproc/2                                         1       0.016       0.011     
Tds.Tokens.decode_done/2                                             3       0.016       0.016     
Process.delete/1                                                     1       0.016       0.011     
Enum.find_list/3                                                     1       0.016       0.011     
:logger.proc_meta/0                                                  1       0.015       0.010     
:counters.get/2                                                      1       0.015       0.010     
:counters.add/3                                                      1       0.015       0.010     
Tds.Messages.encode_header/4                                         3       0.015       0.015     
String.Chars.Tds.Query.to_string/1                                   1       0.015       0.010     
String.Chars.impl_for/1                                              3       0.015       0.015     
SlowGoing.Platform.FloatsTest.__schema__/1                           3       0.015       0.015     
Exception.format_arity/1                                             1       0.015       0.011     
:prim_inet.enc_opt/1                                                 3       0.014       0.014     
:logger_filters.is_prefix/3                                          1       0.014       0.009     
:logger_config.less_or_equal_level/2                                 3       0.014       0.014     
:calendar.dy/1                                                       3       0.014       0.014     
Tds.Types.int_type_size/1                                            3       0.014       0.014     
Ecto.Adapters.SQL.log_stacktrace_info/1                              1       0.014       0.010     
:erlang.setelement/3                                                 3       0.013       0.013     
Ecto.Queryable.impl_for!/1                                           1       0.013       0.008     
Ecto.Query.Planner.merge_cache/3                                     3       0.013       0.013     
:prim_inet.type_opt_1/1                                              3       0.012       0.012     
:prim_inet.send_recv_reply/2                                         2       0.012       0.012     
:ets.lookup_element/3                                                1       0.012       0.012     
:erlang.send/2                                                       1       0.012       0.012     
Logger.get_process_level/1                                           1       0.012       0.007     
Keyword.put_new/3                                                    1       0.012       0.008     
Keyword.fetch/2                                                      1       0.012       0.008     
Ecto.Query.Planner.source_cache/2                                    1       0.012       0.008     
Ecto.Query.Planner.plan_assocs/1                                     1       0.012       0.008     
:erlang.start_timer/4                                                1       0.011       0.011     
:erlang.demonitor/2                                                  1       0.011       0.011     
:erlang.atom_to_list/1                                               2       0.011       0.011     
Tds.Parameter.name/2                                                 1       0.011       0.006     
Enumerable.impl_for/1                                                3       0.011       0.011     
Enum.map_intersperse/3                                               1       0.011       0.007     
Tds.Protocol.mark_ready/1                                            2       0.010       0.010     
SlowGoing.Repo.prepare_opts/2                                        1       0.010       0.006     
Macro.valid_alias?/1                                                 2       0.010       0.010     
List.first/1                                                         1       0.010       0.006     
Ecto.Query.Planner.plan_from/2                                       1       0.010       0.004     
:lists.foreach/2                                                     1       0.009       0.005     
Process.get/1                                                        1       0.009       0.005     
List.wrap/1                                                          2       0.009       0.009     
Inspect.Algebra.group/2                                              2       0.009       0.009     
Inspect.impl_for/1                                                   2       0.009       0.009     
Ecto.Query.Planner.plan_joins/4                                      1       0.009       0.005     
Code.Identifier.unary_op/1                                           2       0.009       0.009     
Code.Identifier.binary_op/1                                          2       0.009       0.009     
:erlang.error/3                                                      1       0.008       0.008     
:erlang.cancel_timer/2                                               1       0.008       0.008     
:calendar.is_leap_year1/1                                            2       0.008       0.008     
Ecto.Query.Planner.expr_to_cache/1                                   2       0.008       0.008     
DBConnection.past_event/3                                            2       0.008       0.008     
:erlang.monitor/2                                                    1       0.007       0.007     
:unicode.characters_to_binary/2                                      1       0.006       0.006     
:os.system_time/1                                                    1       0.006       0.006     
:maps.from_list/1                                                    1       0.006       0.006     
:ets.whereis/1                                                       1       0.006       0.006     
:erlang.whereis/1                                                    1       0.006       0.006     
:erlang.min/2                                                        1       0.006       0.006     
Tds.Tokens.decode_returnstatus/2                                     1       0.006       0.006     
Logger.add_elixir_domain/1                                           1       0.006       0.006     
Ecto.Query.Planner.plan_source/3                                     1       0.006       0.006     
DBConnection.log_result/1                                            1       0.006       0.006     
:logger_filters.on_match/2                                           1       0.005       0.005     
:logger.get_process_metadata/0                                       1       0.005       0.005     
:lists.prefix/2                                                      1       0.005       0.005     
:erts_internal.map_next/3                                            1       0.005       0.005     
:erlang.monotonic_time/1                                             1       0.005       0.005     
:erlang.group_leader/0                                               1       0.005       0.005     
:erlang.erase/1                                                      1       0.005       0.005     
:calendar.year_day_to_date2/2                                        1       0.005       0.005     
:atomics.get/2                                                       1       0.005       0.005     
:atomics.add/3                                                       1       0.005       0.005     
anonymous fn/1 in Tds.Protocol.message/3                             1       0.005       0.005     
Tds.Parameter.do_name/3                                              1       0.005       0.005     
SlowGoing.Repo.prepare_query/3                                       1       0.005       0.005     
Logger.Handler.erlang_level_to_elixir_level/1                        1       0.005       0.005     
Logger.Handler.do_log/4                                              1       0.005       0.005     
anonymous fn/2 in Kernel.struct/2                                    1       0.005       0.005     
Ecto.Repo.Queryable.postprocessor/4                                  1       0.005       0.005     
Ecto.Queryable.impl_for/1                                            1       0.005       0.005     
Ecto.Query.Planner.plan_select/2                                     1       0.005       0.005     
Ecto.Query.Planner.build_meta/2                                      1       0.005       0.005     
Ecto.Adapters.SQL.put_source/2                                       1       0.005       0.005     
Ecto.Adapters.SQL.log_ok_error/1                                     1       0.005       0.005     
DBConnection.Query.Tds.Query.encode/3                                1       0.005       0.005     
DBConnection.Holder.augment_disconnect/1                             1       0.005       0.005     
:maps.to_list_internal/1                                             1       0.004       0.004     
:lists.foreach_1/2                                                   1       0.004       0.004     
:erlang.max/2                                                        1       0.004       0.004     
:calendar.seconds_to_time/1                                          1       0.004       0.004     
SlowGoing.Repo.default_options/1                                     1       0.004       0.004     
Map.get_lazy/3                                                       1       0.004       0.004     
Logger.Handler.elixir_level_to_erlang_level/1                        1       0.004       0.004     
Logger.Filter.silence_logger_exit/2                                  1       0.004       0.004     
List.first/2                                                         1       0.004       0.004     
Enum.unzip/1                                                         1       0.004       0.004     
Enum.map_intersperse_list/3                                          1       0.004       0.004     
Ecto.Queryable.Ecto.Query.to_query/1                                 1       0.004       0.004     
Ecto.Query.Planner.plan_joins/8                                      1       0.004       0.004     
Ecto.Query.Planner.plan_ctes/2                                       1       0.004       0.004     
Ecto.Query.Planner.plan_assocs/3                                     1       0.004       0.004     
Ecto.Query.Planner.ensure_select/2                                   1       0.004       0.004     
Ecto.Adapters.SQL.with_log/3                                         1       0.004       0.004     
Ecto.Adapters.SQL.sql_color/1                                        1       0.004       0.004     
Ecto.Adapters.SQL.key/1                                              1       0.004       0.004     
DBConnection.Query.Tds.Query.parse/2                                 1       0.004       0.004     
DBConnection.handle_common_result/3                                  1       0.004       0.004     
DBConnection.entry_result/1                                          1       0.004       0.004     
:erlang.make_ref/0                                                   1       0.003       0.003     
:erlang.list_to_tuple/1                                              1       0.003       0.003     
Ecto.Repo.Queryable.preprocessor/3                                   1       0.003       0.003     
DBConnection.Query.Tds.Query.describe/2                              1       0.003       0.003     
:undefined                                                           0       0.000       0.000     

```


And here if we group by caller

```
Warmup...
[error] Tds.Protocol (#PID<0.436.0>) disconnected: ** (DBConnection.ConnectionError) client #PID<0.96.0> timed out because it queued and checked out the connection for longer than 5000ms

#PID<0.96.0> was at location:

    (tds 2.3.4) lib/tds/tokens.ex:547: Tds.Tokens.decode_row_columns/3
    (tds 2.3.4) lib/tds/tokens.ex:199: Tds.Tokens.decode_row/2
    (tds 2.3.4) lib/tds/tokens.ex:65: Tds.Tokens.decode_tokens/2
    (tds 2.3.4) lib/tds/tokens.ex:72: Tds.Tokens.decode_tokens/2
    (tds 2.3.4) lib/tds/messages.ex:153: Tds.Messages.parse/3
    (tds 2.3.4) lib/tds/protocol.ex:483: Tds.Protocol.decode/2
    (tds 2.3.4) lib/tds/protocol.ex:544: Tds.Protocol.send_query/2
    (tds 2.3.4) lib/tds/protocol.ex:175: Tds.Protocol.handle_execute/4
    (db_connection 2.6.0) lib/db_connection/holder.ex:354: DBConnection.Holder.holder_apply/4
    (db_connection 2.6.0) lib/db_connection.ex:1512: DBConnection.run_execute/5
    (db_connection 2.6.0) lib/db_connection.ex:1607: DBConnection.run/6
    (db_connection 2.6.0) lib/db_connection.ex:743: DBConnection.parsed_prepare_execute/5
    (db_connection 2.6.0) lib/db_connection.ex:735: DBConnection.prepare_execute/4
    (ecto_sql 3.11.1) lib/ecto/adapters/sql.ex:960: Ecto.Adapters.SQL.execute!/5
    (ecto_sql 3.11.1) lib/ecto/adapters/sql.ex:952: Ecto.Adapters.SQL.execute/6
    (ecto 3.11.1) lib/ecto/repo/queryable.ex:232: Ecto.Repo.Queryable.execute/4
    (ecto 3.11.1) lib/ecto/repo/queryable.ex:19: Ecto.Repo.Queryable.all/3
    (mix 1.14.3) lib/mix/tasks/profile.fprof.ex:190: Mix.Tasks.Profile.Fprof.profile_and_analyse/2
    (mix 1.14.3) lib/mix/tasks/profile.fprof.ex:180: Mix.Tasks.Profile.Fprof.profile/2
    (elixir 1.14.3) src/elixir_compiler.erl:66: :elixir_compiler.dispatch/4

[debug] QUERY OK source="floats_test" db=33444.6ms decode=2.9ms queue=12.9ms idle=23.1ms
SELECT TOP(10000) f0.[float_one], f0.[float_two], f0.[float_three], f0.[float_four], f0.[float_five], f0.[float_six], f0.[float_seven], f0.[float_eight], f0.[float_nine], f0.[int_one], f0.[int_two], f0.[int_three] FROM [floats_test] AS f0 []
[90m↳ Mix.Tasks.Profile.Fprof.profile_and_analyse/2, at: lib/mix/tasks/profile.fprof.ex:190[0m
Reading trace data...
..................................................
.........................[error] Tds.Protocol (#PID<0.443.0>) disconnected: ** (DBConnection.ConnectionError) client #PID<0.96.0> timed out because it queued and checked out the connection for longer than 5000ms

#PID<0.96.0> was at location:

    (tds 2.3.4) lib/tds/tokens.ex:547: Tds.Tokens.decode_row_columns/3
    (tds 2.3.4) lib/tds/tokens.ex:199: Tds.Tokens.decode_row/2
    (tds 2.3.4) lib/tds/tokens.ex:65: Tds.Tokens.decode_tokens/2
    (tds 2.3.4) lib/tds/tokens.ex:72: Tds.Tokens.decode_tokens/2
    (tds 2.3.4) lib/tds/messages.ex:153: Tds.Messages.parse/3
    (tds 2.3.4) lib/tds/protocol.ex:483: Tds.Protocol.decode/2
    (tds 2.3.4) lib/tds/protocol.ex:544: Tds.Protocol.send_query/2
    (tds 2.3.4) lib/tds/protocol.ex:175: Tds.Protocol.handle_execute/4
    (db_connection 2.6.0) lib/db_connection/holder.ex:354: DBConnection.Holder.holder_apply/4
    (db_connection 2.6.0) lib/db_connection.ex:1512: DBConnection.run_execute/5
    (db_connection 2.6.0) lib/db_connection.ex:1607: DBConnection.run/6
    (db_connection 2.6.0) lib/db_connection.ex:743: DBConnection.parsed_prepare_execute/5
    (db_connection 2.6.0) lib/db_connection.ex:735: DBConnection.prepare_execute/4
    (ecto_sql 3.11.1) lib/ecto/adapters/tds/connection.ex:52: Ecto.Adapters.Tds.Connection.execute/4
    (ecto_sql 3.11.1) lib/ecto/adapters/sql.ex:996: Ecto.Adapters.SQL.execute!/5
    (ecto_sql 3.11.1) lib/ecto/adapters/sql.ex:952: Ecto.Adapters.SQL.execute/6
    (ecto 3.11.1) lib/ecto/repo/queryable.ex:232: Ecto.Repo.Queryable.execute/4
    (ecto 3.11.1) lib/ecto/repo/queryable.ex:19: Ecto.Repo.Queryable.all/3
    fprof.erl:213: :fprof.apply_start_stop/4

........................,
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
..........................................[debug] QUERY OK source="floats_test" db=43376.9ms decode=152.9ms queue=5.0ms idle=1684.0ms
SELECT TOP(10000) f0.[float_one], f0.[float_two], f0.[float_three], f0.[float_four], f0.[float_five], f0.[float_six], f0.[float_seven], f0.[float_eight], f0.[float_nine], f0.[int_one], f0.[int_two], f0.[int_three] FROM [floats_test] AS f0 []
[90m↳ :fprof.apply_start_stop/4, at: fprof.erl:213[0m
.......,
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
.................................................,
..................................................
.................................................,
..................................................
.................................................,
..............
End of trace!
Processing data...
Creating output...
Done!

                                                                   CNT    ACC (ms)    OWN (ms)     
Total                                                          1322945   49403.551   48151.969     

:undefined                                                           0   49403.551       0.024     
  :fprof.apply_start_stop/4                                          0   49403.551       0.024  <--
    anonymous fn/0 in :elixir_compiler_1.__FILE__/1                  1   49403.527       0.007     
    :suspend                                                         1       0.000       0.000     

:fprof.apply_start_stop/4                                            1   49403.527       0.007     
  anonymous fn/0 in :elixir_compiler_1.__FILE__/1                    1   49403.527       0.007  <--
    SlowGoing.Run.fetch_all/0                                        1   49403.520       0.020     

anonymous fn/0 in :elixir_compiler_1.__FILE__/1                      1   49403.520       0.020     
  SlowGoing.Run.fetch_all/0                                          1   49403.520       0.020  <--
    SlowGoing.Repo.all/1                                             1   49403.491       0.006     
    SlowGoing.Platform.FloatsTest.__schema__/1                       2       0.009       0.009     

SlowGoing.Run.fetch_all/0                                            1   49403.491       0.006     
  SlowGoing.Repo.all/1                                               1   49403.491       0.006  <--
    SlowGoing.Repo.all/2                                             1   49403.485       0.020     

SlowGoing.Repo.all/1                                                 1   49403.485       0.020     
  SlowGoing.Repo.all/2                                               1   49403.485       0.020  <--
    Ecto.Repo.Queryable.all/3                                        1   49403.302       0.019     
    Ecto.Repo.Supervisor.tuplet/2                                    1       0.147       0.031     
    SlowGoing.Repo.prepare_opts/2                                    1       0.010       0.006     
    Process.get/2                                                    1       0.006       0.006     

SlowGoing.Repo.all/2                                                 1   49403.302       0.019     
  Ecto.Repo.Queryable.all/3                                          1   49403.302       0.019  <--
    Ecto.Repo.Queryable.execute/4                                    1   49403.252       0.053     
    Ecto.Queryable.to_query/1                                        1       0.027       0.011     
    Ecto.Query.Planner.ensure_select/2                               1       0.004       0.004     

Ecto.Repo.Queryable.all/3                                            1   49403.252       0.053     
  Ecto.Repo.Queryable.execute/4                                      1   49403.252       0.053  <--
    Ecto.Adapters.Tds.execute/5                                      1   43540.187       0.006     
    Ecto.Repo.Preloader.query/6                                      1    5613.598       0.009     
    Ecto.Repo.Assoc.query/4                                          1     248.405       0.006     
    Ecto.Query.Planner.query/5                                       1       0.974       0.015     
    Ecto.Query.Planner.attach_prefix/2                               1       0.021       0.009     
    Ecto.Repo.Queryable.preprocessor/3                               1       0.005       0.005     
    Ecto.Repo.Queryable.postprocessor/4                              1       0.005       0.005     
    SlowGoing.Repo.prepare_query/3                                   1       0.004       0.004     

Ecto.Repo.Queryable.execute/4                                        1   43540.187       0.006     
  Ecto.Adapters.Tds.execute/5                                        1   43540.187       0.006  <--
    Ecto.Adapters.SQL.execute/6                                      1   43540.181       0.015     

Ecto.Adapters.Tds.execute/5                                          1   43540.181       0.015     
  Ecto.Adapters.SQL.execute/6                                        1   43540.181       0.015  <--
    Ecto.Adapters.SQL.execute!/5                                     1   43540.162       0.009     
    Ecto.Adapters.SQL.put_source/2                                   1       0.004       0.004     

Ecto.Adapters.SQL.execute/6                                          1   43540.162       0.009     
  Ecto.Adapters.SQL.execute!/5                                       1   43540.162       0.009  <--
    Ecto.Adapters.SQL.sql_call/5                                     1   43540.153       0.028     

Ecto.Adapters.SQL.execute!/5                                         1   43540.153       0.028     
  Ecto.Adapters.SQL.sql_call/5                                       1   43540.153       0.028  <--
    Ecto.Adapters.Tds.Connection.execute/4                           1   43540.095       0.027     
    Ecto.Adapters.SQL.get_conn_or_pool/1                             1       0.018       0.010     
    :erlang.++/2                                                     2       0.008       0.008     
    Ecto.Adapters.SQL.with_log/3                                     1       0.004       0.004     

Ecto.Adapters.SQL.sql_call/5                                         1   43540.095       0.027     
  Ecto.Adapters.Tds.Connection.execute/4                             1   43540.095       0.027  <--
    DBConnection.prepare_execute/4                                   1   43539.939       0.023     
    Keyword.put/3                                                    1       0.094       0.014     
    Ecto.Adapters.Tds.Connection.prepare_params/1                    1       0.018       0.009     
    Keyword.put_new/3                                                1       0.017       0.009     

Ecto.Adapters.Tds.Connection.execute/4                               1   43539.939       0.023     
  DBConnection.prepare_execute/4                                     1   43539.939       0.023  <--
    DBConnection.parsed_prepare_execute/5                            1   43534.935       0.014     
    DBConnection.log/4                                               1       4.918       0.005     
    DBConnection.parse/3                                             1       0.036       0.008     
    DBConnection.meter/1                                             1       0.027       0.008     

DBConnection.prepare_execute/4                                       1   43534.935       0.014     
  DBConnection.parsed_prepare_execute/5                              1   43534.935       0.014  <--
    DBConnection.run/6                                               1   43381.979       0.019     
    DBConnection.decode/4                                            1     152.942       0.015     

DBConnection.parsed_prepare_execute/5                                1   43381.979       0.019     
  DBConnection.run/6                                                 1   43381.979       0.019  <--
    DBConnection.run_prepare_execute/5                               1   43381.426       0.016     
    DBConnection.checkout/3                                          1       0.465       0.051     
    DBConnection.checkin/1                                           1       0.069       0.006     

DBConnection.run/6                                                   1   43381.426       0.016     
  DBConnection.run_prepare_execute/5                                 1   43381.426       0.016  <--
    DBConnection.run_execute/5                                       1   43376.713       0.016     
    DBConnection.run_prepare/4                                       1       4.661       0.011     
    DBConnection.encode/5                                            1       0.036       0.009     

DBConnection.run_execute/5                                           1   43376.683       0.007     
DBConnection.prepare/4                                               1       4.568       0.005     
  DBConnection.Holder.handle/4                                       2   43381.251       0.012  <--
    DBConnection.Holder.handle_or_cleanup/5                          2   43381.239       0.033     

DBConnection.Holder.handle/4                                         2   43381.239       0.033     
  DBConnection.Holder.handle_or_cleanup/5                            2   43381.239       0.033  <--
    DBConnection.Holder.holder_apply/4                               2   43381.184       0.036     
    :ets.lookup/2                                                    2       0.013       0.013     
    :erlang.++/2                                                     2       0.009       0.009     

DBConnection.Holder.handle_or_cleanup/5                              2   43381.184       0.036     
  DBConnection.Holder.holder_apply/4                                 2   43381.184       0.036  <--
    Tds.Protocol.handle_execute/4                                    1   43376.619       0.036     
    Tds.Protocol.handle_prepare/3                                    1       4.501       0.033     
    :ets.update_element/3                                            2       0.024       0.024     
    DBConnection.Holder.augment_disconnect/1                         1       0.004       0.004     

Tds.Protocol.send_query/2                                            1   43375.826       0.044     
Tds.Protocol.send_prepare/3                                          1       4.339       0.052     
Tds.Protocol.send_close/3                                            1       0.638       0.055     
  Tds.Protocol.msg_send/2                                            3   43380.803       0.151  <--
    Tds.Protocol.decode/2                                            2   43358.653       0.032     
    Tds.Protocol.msg_recv/1                                          2      18.961       0.046     
    Tds.Messages.encode_msg/2                                        3       1.155       0.015     
    :erlang.iolist_to_binary/1                                       2       0.713       0.624     
    Tds.Protocol.setopts/2                                           3       0.584       0.020     
    Enum.reduce_while/3                                              3       0.484       0.033     
    Tds.Utils.use_elixir_calendar_types/1                            3       0.059       0.018     
    Keyword.get/3                                                    3       0.043       0.026     

DBConnection.run_prepare_execute/5                                   1   43376.713       0.016     
  DBConnection.run_execute/5                                         1   43376.713       0.016  <--
    DBConnection.Holder.handle/4                                     1   43376.683       0.007     
    DBConnection.event/2                                             1       0.014       0.008     

DBConnection.Holder.holder_apply/4                                   1   43376.619       0.036     
  Tds.Protocol.handle_execute/4                                      1   43376.619       0.036  <--
    Tds.Protocol.send_query/2                                        1   43375.835       0.009     
    Tds.Protocol.handle_close/3                                      1       0.681       0.012     
    Access.get/2                                                     1       0.020       0.005     
    Process.put/2                                                    1       0.016       0.011     
    Process.delete/1                                                 1       0.016       0.012     
    Keyword.get/3                                                    1       0.015       0.010     

Tds.Protocol.handle_execute/4                                        1   43375.835       0.009     
  Tds.Protocol.send_query/2                                          1   43375.835       0.009  <--
    Tds.Protocol.msg_send/2                                          1   43375.826       0.044     

Tds.Protocol.msg_send/2                                              2   43358.653       0.032     
  Tds.Protocol.decode/2                                              2   43358.653       0.032  <--
    Tds.Messages.parse/3                                             2   43358.527       0.050     
    Tds.Protocol.message/3                                           2       0.094       0.048     

Tds.Protocol.decode/2                                                2   43358.527       0.050     
  Tds.Messages.parse/3                                               2   43358.527       0.050  <--
    Tds.Tokens.decode_tokens/1                                       2   43206.933       0.012     
    Enum.reduce/3                                                    2     151.535       0.013     
    Enum.reverse/1                                                   1       0.005       0.005     
    :erlang.setelement/3                                             1       0.004       0.004     

Tds.Messages.parse/3                                                 2   43206.933       0.012     
  Tds.Tokens.decode_tokens/1                                         2   43206.933       0.012  <--
    Tds.Tokens.decode_tokens/2                                       2   43206.921      73.948     

Tds.Tokens.decode_tokens/1                                           2   43206.921      73.948     
Tds.Tokens.decode_tokens/2                                       10007       0.000      81.770     
  Tds.Tokens.decode_tokens/2                                     10009   43206.921     155.718  <--
    Tds.Tokens.decode_row/2                                      10000   43045.803      90.579     
    Tds.Tokens.decode_colmetadata/2                                  2       3.586       0.018     
    :suspend                                                        11       1.312       0.000     
    :garbage_collect                                                14       0.332       0.332     
    Tds.Tokens.decode_returnvalue/2                                  1       0.133       0.021     
    Tds.Tokens.decode_doneproc/2                                     1       0.014       0.010     
    Tds.Tokens.decode_doneinproc/2                                   1       0.014       0.008     
    Tds.Tokens.decode_returnstatus/2                                 1       0.005       0.005     
    Tds.Tokens.decode_done/2                                         1       0.004       0.004     
    Tds.Tokens.decode_tokens/2                                   10007       0.000      81.770     

Tds.Tokens.decode_tokens/2                                       10000   43045.803      90.579     
  Tds.Tokens.decode_row/2                                        10000   43045.803      90.579  <--
    Tds.Tokens.decode_row_columns/2                              10000   42953.281      54.510     
    :suspend                                                        14       1.382       0.000     
    :garbage_collect                                                19       0.561       0.561     

Tds.Tokens.decode_row/2                                          10000   42953.281      54.510     
  Tds.Tokens.decode_row_columns/2                                10000   42953.281      54.510  <--
    Tds.Tokens.decode_row_columns/3                              10000   42898.384     130.136     
    :garbage_collect                                                 9       0.373       0.373     
    :suspend                                                         1       0.014       0.000     

Tds.Tokens.decode_row_columns/2                                  10000   42898.384     130.136     
Tds.Tokens.decode_row_columns/3                                 120000       0.000    1579.443     
  Tds.Tokens.decode_row_columns/3                               130000   42898.384    1709.579  <--
    Tds.Tokens.decode_row_column/2                              120000   39999.957     702.629     
    Enum.reverse/1                                               10000    1148.535     103.414     
    :garbage_collect                                               298      31.417      31.417     
    :suspend                                                       107       8.896       0.000     
    Tds.Tokens.decode_row_columns/3                             120000       0.000    1579.443     

Tds.Tokens.decode_row_columns/3                                 120000   39999.957     702.629     
  Tds.Tokens.decode_row_column/2                                120000   39999.957     702.629  <--
    Tds.Types.decode_data/2                                     120000   39260.731   28606.607     
    :garbage_collect                                               359      35.312      35.312     
    :suspend                                                        22       1.285       0.000     

Tds.Tokens.decode_row_column/2                                  120000   39260.731   28606.607     
Tds.Tokens.decode_returnvalue/2                                      1       0.005       0.005     
  Tds.Types.decode_data/2                                       120001   39260.736   28606.612  <--
    :lists.member/2                                              90000    8304.798     959.601     
    :garbage_collect                                              9493    1233.812    1233.812     
    :suspend                                                     10038    1115.514       0.000     

:lists.member/2                                                  51868    7345.197    7345.197     
Tds.Types.decode_data/2                                           9493    1233.812    1233.812     
:lists.reverse/2                                                  6259     924.690     924.690     
Tds.Tokens.decode_row_column/2                                     359      35.312      35.312     
Tds.Tokens.decode_row_columns/3                                    298      31.417      31.417     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4                 6       6.274       6.274     
DBConnection.Query.Tds.Query.do_decode/3                             3       3.508       3.508     
Enum.reverse/1                                                      28       3.294       3.294     
Ecto.Repo.Queryable.process/4                                        7       2.884       2.884     
Ecto.Type.adapter_load/3                                             8       2.243       2.243     
Ecto.Type.of_base_type?/2                                            6       2.071       2.071     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                           7       1.975       1.975     
anonymous fn/2 in Tds.Messages.parse/3                               4       1.154       1.154     
Tds.Tokens.decode_row/2                                             19       0.561       0.561     
Tds.Tokens.decode_row_columns/2                                      9       0.373       0.373     
Tds.Tokens.decode_tokens/2                                          14       0.332       0.332     
Enum.map_reduce/3                                                    1       0.199       0.199     
:erts_internal.port_control/3                                        2       0.089       0.089     
:erlang.port_get_data/1                                              3       0.075       0.075     
:erlang.iolist_to_binary/1                                           1       0.027       0.027     
Tds.Protocol.next_tds_pkg/4                                          1       0.025       0.025     
:prim_inet.async_recv/3                                              1       0.023       0.023     
Tds.Types.decode_info/1                                              1       0.019       0.019     
  :garbage_collect                                               68398    9595.554    9595.554  <--

Tds.Types.decode_data/2                                          90000    8304.798     959.601     
Tds.Types.decode_info/1                                             75       0.333       0.333     
Macro.inner_classify/1                                               4       0.017       0.017     
  :lists.member/2                                                90079    8305.148     959.951  <--
    :garbage_collect                                             51868    7345.197    7345.197     

Ecto.Repo.Preloader.query/6                                          1    5613.589       0.008     
Ecto.Repo.Assoc.query/4                                              1     248.399       0.005     
Ecto.Query.Planner.plan_wheres/2                                     2       0.019       0.011     
Ecto.Query.Planner.plan_combinations/2                               1       0.010       0.006     
  Enum.map/2                                                         5    5862.017       0.030  <--
    Enum."-map/2-lists^map/1-0-"/2                                   5    5861.987     137.999     

Enum.map/2                                                           5    5861.987     137.999     
Enum."-map/2-lists^map/1-0-"/2                                   20000       0.000     149.688     
  Enum."-map/2-lists^map/1-0-"/2                                 20005    5861.987     287.687  <--
    anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4        10000    5469.297      91.479     
    anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3         10000      99.016      55.512     
    :suspend                                                        31       5.987       0.000     
    Enum."-map/2-lists^map/1-0-"/2                               20000       0.000     149.688     

Ecto.Repo.Queryable.execute/4                                        1    5613.598       0.009     
  Ecto.Repo.Preloader.query/6                                        1    5613.598       0.009  <--
    Enum.map/2                                                       1    5613.589       0.008     

Enum."-map/2-lists^map/1-0-"/2                                   10000    5469.297      91.479     
  anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4          10000    5469.297      91.479  <--
    Ecto.Repo.Queryable.process/4                                10000    5375.348      55.944     
    :suspend                                                        13       2.470       0.000     

anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4            10000    5375.348      55.944     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4            120000       0.000    1094.012     
  Ecto.Repo.Queryable.process/4                                 130000    5375.348    1149.956  <--
    Ecto.Repo.Queryable.process_args/4                           10000    5316.637      55.939     
    Ecto.Type.adapter_load/3                                    120000    1637.053    1097.457     
    :suspend                                                       139      25.600       0.000     
    :garbage_collect                                                 7       2.884       2.884     

Ecto.Repo.Queryable.process/4                                    10000    5316.637      55.939     
  Ecto.Repo.Queryable.process_args/4                             10000    5316.637      55.939  <--
    Enum.map_reduce/3                                            10000    5259.790      55.391     
    :suspend                                                         4       0.908       0.000     

Ecto.Repo.Queryable.process_args/4                               10000    5259.790      55.391     
Ecto.Query.Planner.merge_cache/6                                     6       0.054       0.030     
Ecto.Adapters.Tds.Connection.prepare_params/1                        1       0.009       0.006     
  Enum.map_reduce/3                                              10007    5259.853      55.427  <--
    Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                   10007    5203.700     866.815     
    :suspend                                                         6       0.527       0.000     
    :garbage_collect                                                 1       0.199       0.199     

Enum.map_reduce/3                                                10007    5203.700     866.815     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                      120000       0.000     863.186     
  Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                    130007    5203.700    1730.001  <--
    anonymous fn/4 in Ecto.Repo.Queryable.process_args/4        120000    3440.362     664.256     
    :suspend                                                       166      31.362       0.000     
    :garbage_collect                                                 7       1.975       1.975     
    Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                  120000       0.000     863.186     

Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                      120000    3440.362     664.256     
  anonymous fn/4 in Ecto.Repo.Queryable.process_args/4          120000    3440.362     664.256  <--
    :suspend                                                        61      13.050       0.000     
    :garbage_collect                                                 6       6.274       6.274     
    Ecto.Repo.Queryable.process/4                               120000       0.000    1094.012     

Ecto.Repo.Queryable.process/4                                   120000    1637.053    1097.457     
  Ecto.Type.adapter_load/3                                      120000    1637.053    1097.457  <--
    Ecto.Type.of_base_type?/2                                   120000     511.935     501.588     
    :suspend                                                       130      25.418       0.000     
    :garbage_collect                                                 8       2.243       2.243     

Tds.Types.decode_data/2                                          10038    1115.514       0.000     
Enum."-map_reduce/3-lists^mapfoldl/2-0-"/3                         166      31.362       0.000     
Ecto.Repo.Queryable.process/4                                      139      25.600       0.000     
Ecto.Type.adapter_load/3                                           130      25.418       0.000     
anonymous fn/4 in Ecto.Repo.Queryable.process_args/4                61      13.050       0.000     
Tds.Tokens.decode_row_columns/3                                    107       8.896       0.000     
Ecto.Type.of_base_type?/2                                           48       8.276       0.000     
Enum."-map/2-lists^map/1-0-"/2                                      31       5.987       0.000     
anonymous fn/3 in Ecto.Repo.Queryable.postprocessor/4               13       2.470       0.000     
Enum."-reduce/3-lists^foldl/2-0-"/3                                  8       1.808       0.000     
DBConnection.Query.Tds.Query.do_decode/3                            12       1.691       0.000     
Tds.Tokens.decode_row/2                                             14       1.382       0.000     
Enum.reverse/1                                                      13       1.366       0.000     
Tds.Tokens.decode_tokens/2                                          11       1.312       0.000     
Tds.Tokens.decode_row_column/2                                      22       1.285       0.000     
:prim_inet.recv0/3                                                   3       1.241       0.000     
Ecto.Repo.Queryable.process_args/4                                   4       0.908       0.000     
Ecto.Repo.Queryable.preprocess/4                                     5       0.853       0.000     
anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3                 3       0.849       0.000     
anonymous fn/2 in Tds.Messages.parse/3                               5       0.748       0.000     
anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3              3       0.665       0.000     
Enum.map_reduce/3                                                    6       0.527       0.000     
Map.get/2                                                            1       0.128       0.000     
:erlang.port_control/3                                               2       0.090       0.000     
DBConnection.Holder.checkout_call/5                                  1       0.080       0.000     
:erlang.iolist_to_binary/1                                           1       0.062       0.000     
Tds.Tokens.decode_row_columns/2                                      1       0.014       0.000     
:fprof.apply_start_stop/4                                            1       0.000       0.000     
  :suspend                                                       10849    1251.582       0.000  <--

Tds.Tokens.decode_row_columns/3                                  10000    1148.535     103.414     
Tds.Tokens.decode_columns/3                                          2       0.032       0.023     
Tds.Protocol.msg_recv/2                                              2       0.025       0.014     
Tds.Messages.transform/3                                             1       0.016       0.011     
Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.016       0.010     
Ecto.Query.Planner.plan_sources/2                                    2       0.008       0.008     
Tds.Messages.parse/3                                                 1       0.005       0.005     
Ecto.Query.Planner.plan_cache/3                                      1       0.004       0.004     
  Enum.reverse/1                                                 10010    1148.641     103.489  <--
    :lists.reverse/2                                             10005    1040.492     115.802     
    :garbage_collect                                                28       3.294       3.294     
    :suspend                                                        13       1.366       0.000     

Enum.reverse/1                                                   10005    1040.492     115.802     
:lists.reverse/1                                                    14       0.058       0.058     
  :lists.reverse/2                                               10019    1040.550     115.860  <--
    :garbage_collect                                              6259     924.690     924.690     

Ecto.Type.adapter_load/3                                        120000     511.935     501.588     
  Ecto.Type.of_base_type?/2                                     120000     511.935     501.588  <--
    :suspend                                                        48       8.276       0.000     
    :garbage_collect                                                 6       2.071       2.071     

Ecto.Repo.Queryable.execute/4                                        1     248.405       0.006     
  Ecto.Repo.Assoc.query/4                                            1     248.405       0.006  <--
    Enum.map/2                                                       1     248.399       0.005     

DBConnection.parsed_prepare_execute/5                                1     152.942       0.015     
  DBConnection.decode/4                                              1     152.942       0.015  <--
    DBConnection.Query.decode/3                                      1     152.913       0.011     
    DBConnection.event/2                                             1       0.014       0.008     

DBConnection.decode/4                                                1     152.913       0.011     
  DBConnection.Query.decode/3                                        1     152.913       0.011  <--
    DBConnection.Query.Tds.Query.decode/3                            1     152.888       0.017     
    DBConnection.Query.impl_for!/1                                   1       0.014       0.010     

DBConnection.Query.decode/3                                          1     152.888       0.017     
  DBConnection.Query.Tds.Query.decode/3                              1     152.888       0.017  <--
    DBConnection.Query.Tds.Query.do_decode/3                         1     152.848       0.010     
    Access.get/2                                                     1       0.023       0.009     

DBConnection.Query.Tds.Query.decode/3                                1     152.848       0.010     
DBConnection.Query.Tds.Query.do_decode/3                         10000       0.000     105.648     
  DBConnection.Query.Tds.Query.do_decode/3                       10001     152.848     105.658  <--
    anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3      10000      41.991      41.326     
    :garbage_collect                                                 3       3.508       3.508     
    :suspend                                                        12       1.691       0.000     
    DBConnection.Query.Tds.Query.do_decode/3                     10000       0.000     105.648     

Tds.Messages.parse/3                                                 2     151.535       0.013     
Ecto.Query.Planner.traverse_exprs/4                                  1       0.644       0.005     
DBConnection.LogEntry.parse_times/2                                  1       0.095       0.007     
Kernel.struct/3                                                      1       0.024       0.005     
Ecto.Query.Planner.merge_cache/6                                     1       0.000       0.005     
Ecto.Query.Planner.cast_and_merge_params/5                           3       0.000       0.015     
  Enum.reduce/3                                                      9     152.298       0.050  <--
    Enum."-reduce/3-lists^foldl/2-0-"/3                              9     152.268       0.072     

Enum.reduce/3                                                        9     152.268       0.072     
Enum."-reduce/3-lists^foldl/2-0-"/3                              10026       0.000     104.682     
  Enum."-reduce/3-lists^foldl/2-0-"/3                            10035     152.268     104.754  <--
    anonymous fn/2 in Tds.Messages.parse/3                       10002      45.141      42.824     
    :suspend                                                         8       1.808       0.000     
    anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4           13       0.505       0.111     
    anonymous fn/2 in Tds.Messages.parse/3                           5       0.040       0.031     
    DBConnection.LogEntry.parse_time/2                               5       0.032       0.028     
    anonymous fn/2 in Kernel.struct/2                                1       0.005       0.005     
    Enum."-reduce/3-lists^foldl/2-0-"/3                          10026       0.000     104.682     

Enum."-map/2-lists^map/1-0-"/2                                   10000      99.016      55.512     
  anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3           10000      99.016      55.512  <--
    Ecto.Repo.Queryable.preprocess/4                             10000      42.655      41.802     
    :suspend                                                         3       0.849       0.000     

Enum."-reduce/3-lists^foldl/2-0-"/3                              10002      45.141      42.824     
  anonymous fn/2 in Tds.Messages.parse/3                         10002      45.141      42.824  <--
    :garbage_collect                                                 4       1.154       1.154     
    :suspend                                                         5       0.748       0.000     
    Tds.Messages.transform/2                                         1       0.410       0.006     
    :erlang.setelement/3                                             1       0.005       0.005     

anonymous fn/3 in Ecto.Repo.Queryable.preprocessor/3             10000      42.655      41.802     
  Ecto.Repo.Queryable.preprocess/4                               10000      42.655      41.802  <--
    :suspend                                                         5       0.853       0.000     

DBConnection.Query.Tds.Query.do_decode/3                         10000      41.991      41.326     
  anonymous fn/1 in DBConnection.Query.Tds.Query.decode/3        10000      41.991      41.326  <--
    :suspend                                                         3       0.665       0.000     

Tds.Protocol.msg_send/2                                              2      18.961       0.046     
  Tds.Protocol.msg_recv/1                                            2      18.961       0.046  <--
    Tds.Protocol.msg_recv/2                                          2      17.417       0.024     
    :gen_tcp.recv/2                                                  2       1.454       0.026     
    Tds.Protocol.next_tds_pkg/2                                      2       0.044       0.014     

Tds.Protocol.msg_recv/1                                              2      17.417       0.024     
Tds.Protocol.msg_recv/2                                            111       0.000       2.507     
  Tds.Protocol.msg_recv/2                                          113      17.417       2.531  <--
    :gen_tcp.recv/2                                                111      11.757       1.126     
    Tds.Protocol.next_tds_pkg/2                                    111       3.104       0.696     
    Enum.reverse/1                                                   2       0.025       0.014     
    Tds.Protocol.msg_recv/2                                        111       0.000       2.507     

Tds.Protocol.msg_recv/2                                            111      11.757       1.126     
Tds.Protocol.msg_recv/1                                              2       1.454       0.026     
  :gen_tcp.recv/2                                                  113      13.211       1.152  <--
    :inet_tcp.recv/2                                               113      10.482       0.588     
    :inet_db.lookup_socket/1                                       113       1.577       1.020     

:gen_tcp.recv/2                                                    113      10.482       0.588     
  :inet_tcp.recv/2                                                 113      10.482       0.588  <--
    :prim_inet.recv/2                                              113       9.894       0.567     

:inet_tcp.recv/2                                                   113       9.894       0.567     
  :prim_inet.recv/2                                                113       9.894       0.567  <--
    :prim_inet.recv0/3                                             113       9.327       1.035     

:prim_inet.recv/2                                                  113       9.327       1.035     
  :prim_inet.recv0/3                                               113       9.327       1.035  <--
    :prim_inet.async_recv/3                                        113       7.051       1.499     
    :suspend                                                         3       1.241       0.000     

:prim_inet.recv0/3                                                 113       7.051       1.499     
  :prim_inet.async_recv/3                                          113       7.051       1.499  <--
    :prim_inet.ctl_cmd/3                                           113       5.078       1.017     
    :prim_inet.enc_time/1                                          113       0.451       0.451     
    :garbage_collect                                                 1       0.023       0.023     

:prim_inet.async_recv/3                                            113       5.078       1.017     
:prim_inet.setopts/2                                                 3       0.090       0.029     
  :prim_inet.ctl_cmd/3                                             116       5.168       1.046  <--
    :erlang.port_control/3                                         116       4.122       1.071     

DBConnection.prepare_execute/4                                       1       4.918       0.005     
  DBConnection.log/4                                                 1       4.918       0.005  <--
    DBConnection.log/5                                               1       4.913       0.022     

DBConnection.log/4                                                   1       4.913       0.022     
  DBConnection.log/5                                                 1       4.913       0.022  <--
    DBConnection.log/2                                               1       4.757       0.008     
    DBConnection.LogEntry.new/5                                      1       0.125       0.008     
    DBConnection.entry_result/1                                      1       0.005       0.005     
    DBConnection.log_result/1                                        1       0.004       0.004     

DBConnection.log/5                                                   1       4.757       0.008     
  DBConnection.log/2                                                 1       4.757       0.008  <--
    anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                   1       4.749       0.005     

DBConnection.log/2                                                   1       4.749       0.005     
  anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                     1       4.749       0.005  <--
    Ecto.Adapters.SQL.log/4                                          1       4.744       0.078     

anonymous fn/4 in Ecto.Adapters.SQL.with_log/3                       1       4.744       0.078     
  Ecto.Adapters.SQL.log/4                                            1       4.744       0.078  <--
    Logger.__do_log__/4                                              1       4.372       0.010     
    Access.get/2                                                     3       0.055       0.016     
    Logger.__should_log__/2                                          1       0.048       0.014     
    Ecto.Adapters.SQL.log_measurements/3                             1       0.041       0.005     
    :telemetry.execute/3                                             1       0.040       0.013     
    String.Chars.to_string/1                                         1       0.040       0.013     
    Keyword.get/2                                                    2       0.039       0.010     
    Keyword.get/3                                                    2       0.026       0.017     
    Ecto.Adapters.SQL.sql_color/1                                    1       0.005       0.005     

DBConnection.run_prepare_execute/5                                   1       4.661       0.011     
  DBConnection.run_prepare/4                                         1       4.661       0.011  <--
    DBConnection.prepare/4                                           1       4.611       0.017     
    DBConnection.describe/4                                          1       0.039       0.009     

DBConnection.run_prepare/4                                           1       4.611       0.017     
  DBConnection.prepare/4                                             1       4.611       0.017  <--
    DBConnection.Holder.handle/4                                     1       4.568       0.005     
    DBConnection.event/2                                             1       0.021       0.011     
    DBConnection.handle_common_result/3                              1       0.005       0.005     

DBConnection.Holder.holder_apply/4                                   1       4.501       0.033     
  Tds.Protocol.handle_prepare/3                                      1       4.501       0.033  <--
    Tds.Protocol.send_prepare/3                                      1       4.351       0.012     
    Tds.Parameter.prepared_params/1                                  1       0.060       0.018     
    Keyword.get/3                                                    2       0.034       0.022     
    Access.get/2                                                     1       0.023       0.007     

Ecto.Adapters.SQL.log/4                                              1       4.372       0.010     
Logger.__do_log__/4                                                  1       0.000       0.011     
  Logger.__do_log__/4                                                2       4.372       0.021  <--
    :logger.macro_log/4                                              1       2.428       0.006     
    anonymous fn/7 in Ecto.Adapters.SQL.log/4                        1       1.918       0.006     
    Logger.add_elixir_domain/1                                       1       0.005       0.005     
    Logger.__do_log__/4                                              1       0.000       0.011     

Tds.Protocol.handle_prepare/3                                        1       4.351       0.012     
  Tds.Protocol.send_prepare/3                                        1       4.351       0.012  <--
    Tds.Protocol.msg_send/2                                          1       4.339       0.052     

:prim_inet.ctl_cmd/3                                               116       4.122       1.071     
  :erlang.port_control/3                                           116       4.122       1.071  <--
    :erts_internal.port_control/3                                  116       2.954       2.865     
    :suspend                                                         2       0.090       0.000     
    :erlang.error/3                                                  1       0.007       0.007     

Tds.Tokens.decode_tokens/2                                           2       3.586       0.018     
  Tds.Tokens.decode_colmetadata/2                                    2       3.586       0.018  <--
    Tds.Tokens.decode_columns/2                                      2       3.568       0.011     

Tds.Tokens.decode_colmetadata/2                                      2       3.568       0.011     
  Tds.Tokens.decode_columns/2                                        2       3.568       0.011  <--
    Tds.Tokens.decode_columns/3                                      2       3.557       0.021     

Tds.Tokens.decode_columns/2                                          2       3.557       0.021     
Tds.Tokens.decode_columns/3                                         24       0.000       0.250     
  Tds.Tokens.decode_columns/3                                       26       3.557       0.271  <--
    Tds.Tokens.decode_column/1                                      24       3.254       0.341     
    Enum.reverse/1                                                   2       0.032       0.023     
    Tds.Tokens.decode_columns/3                                     24       0.000       0.250     

Tds.Tokens.decode_columns/3                                         24       3.254       0.341     
  Tds.Tokens.decode_column/1                                        24       3.254       0.341  <--
    Tds.Tokens.decode_column_name/1                                 24       1.865       0.220     
    Tds.Types.decode_info/1                                         24       1.048       0.613     

Tds.Protocol.msg_recv/2                                            111       3.104       0.696     
Tds.Protocol.msg_recv/1                                              2       0.044       0.014     
Tds.Protocol.next_tds_pkg/4                                        237       0.000       1.123     
  Tds.Protocol.next_tds_pkg/2                                      350       3.148       1.833  <--
    Tds.Protocol.next_tds_pkg/4                                    239       2.438       1.290     

:erlang.port_control/3                                             116       2.954       2.865     
  :erts_internal.port_control/3                                    116       2.954       2.865  <--
    :garbage_collect                                                 2       0.089       0.089     

Tds.Protocol.next_tds_pkg/2                                        239       2.438       1.290     
  Tds.Protocol.next_tds_pkg/4                                      239       2.438       1.290  <--
    :garbage_collect                                                 1       0.025       0.025     
    Tds.Protocol.next_tds_pkg/2                                    237       0.000       1.123     

Logger.__do_log__/4                                                  1       2.428       0.006     
  :logger.macro_log/4                                                1       2.428       0.006  <--
    :logger.log_allowed/4                                            1       2.422       0.043     

:logger.macro_log/4                                                  1       2.422       0.043     
  :logger.log_allowed/4                                              1       2.422       0.043  <--
    :logger.do_log_allowed/5                                         1       2.226       0.006     
    :logger.add_default_metadata/1                                   1       0.080       0.005     
    :logger_config.get/2                                             1       0.027       0.014     
    :logger.tid/0                                                    1       0.018       0.011     
    :maps.merge/2                                                    3       0.014       0.014     
    :logger.proc_meta/0                                              1       0.014       0.009     

:logger.log_allowed/4                                                1       2.226       0.006     
  :logger.do_log_allowed/5                                           1       2.226       0.006  <--
    :logger_backend.log_allowed/3                                    1       2.220       0.019     

:logger.do_log_allowed/5                                             1       2.220       0.019     
  :logger_backend.log_allowed/3                                      1       2.220       0.019  <--
    :logger_backend.call_handlers/3                                  1       2.133       0.033     
    :logger_backend.apply_filters/4                                  1       0.059       0.010     
    :maps.get/3                                                      2       0.009       0.009     

:logger_backend.log_allowed/3                                        1       2.133       0.033     
:logger_backend.call_handlers/3                                      2       0.000       0.024     
  :logger_backend.call_handlers/3                                    3       2.133       0.057  <--
    Logger.Handler.log/2                                             1       1.816       0.046     
    :logger_config.get/3                                             2       0.114       0.039     
    :logger_backend.apply_filters/4                                  2       0.069       0.017     
    :maps.without/2                                                  1       0.068       0.005     
    :maps.get/3                                                      2       0.009       0.009     
    :logger_backend.call_handlers/3                                  2       0.000       0.024     

Logger.__do_log__/4                                                  1       1.918       0.006     
  anonymous fn/7 in Ecto.Adapters.SQL.log/4                          1       1.918       0.006  <--
    Ecto.Adapters.SQL.log_iodata/7                                   1       1.912       0.041     

anonymous fn/7 in Ecto.Adapters.SQL.log/4                            1       1.912       0.041     
  Ecto.Adapters.SQL.log_iodata/7                                     1       1.912       0.041  <--
    Ecto.Adapters.SQL.log_stacktrace/2                               1       0.764       0.034     
    Ecto.Adapters.SQL.log_ok_source/1                                1       0.652       0.011     
    Ecto.Adapters.SQL.log_time/4                                     4       0.267       0.058     
    Kernel.inspect/2                                                 1       0.183       0.029     
    Ecto.Adapters.SQL.log_ok_error/1                                 1       0.005       0.005     

Tds.Tokens.decode_column/1                                          24       1.865       0.220     
  Tds.Tokens.decode_column_name/1                                   24       1.865       0.220  <--
    Tds.Encoding.UCS2.to_string/1                                   24       1.645       0.131     

:logger_backend.call_handlers/3                                      1       1.816       0.046     
  Logger.Handler.log/2                                               1       1.816       0.046  <--
    Logger.Handler.truncate/2                                        1       1.379       0.008     
    Logger.Utils.timestamp/2                                         1       0.194       0.010     
    Logger.Handler.erlang_metadata_to_elixir_metadata/1              1       0.109       0.025     
    Logger.Handler.threshold/1                                       1       0.043       0.015     
    Logger.Handler.notify/2                                          1       0.032       0.007     
    Logger.Handler.do_log/4                                          1       0.005       0.005     
    Map.get_lazy/3                                                   1       0.004       0.004     
    Logger.Handler.erlang_level_to_elixir_level/1                    1       0.004       0.004     

Tds.Tokens.decode_column_name/1                                     24       1.645       0.131     
Tds.Tokens.decode_returnvalue/2                                      1       0.064       0.006     
  Tds.Encoding.UCS2.to_string/1                                     25       1.709       0.137  <--
    Tds.Utils.decode_chars/2                                        25       1.572       0.259     

:gen_tcp.recv/2                                                    113       1.577       1.020     
:gen_tcp.send/2                                                      3       0.044       0.028     
  :inet_db.lookup_socket/1                                         116       1.621       1.048  <--
    :erlang.port_get_data/1                                        116       0.573       0.498     

Tds.Encoding.UCS2.to_string/1                                       25       1.572       0.259     
  Tds.Utils.decode_chars/2                                          25       1.572       0.259  <--
    Application.get_env/3                                           25       1.138       0.318     
    Excoding.decode/2                                               25       0.175       0.175     

Tds.Utils.decode_chars/2                                            25       1.138       0.318     
Tds.Utils.encode_chars/2                                             9       0.426       0.104     
  Application.get_env/3                                             34       1.564       0.422  <--
    :application.get_env/3                                          34       0.982       0.299     
    Application.maybe_warn_on_app_env_key/2                         34       0.160       0.160     

Logger.Handler.log/2                                                 1       1.379       0.008     
  Logger.Handler.truncate/2                                          1       1.379       0.008  <--
    Logger.Utils.truncate/2                                          1       1.371       0.011     

Logger.Handler.truncate/2                                            1       1.371       0.011     
  Logger.Utils.truncate/2                                            1       1.371       0.011  <--
    Logger.Utils.truncate_n/2                                        1       1.360       0.005     

Logger.Utils.truncate/2                                              1       1.360       0.005     
Logger.Utils.truncate_n_list/3                                      77       0.000       0.339     
  Logger.Utils.truncate_n/2                                         78       1.360       0.344  <--
    Logger.Utils.truncate_n_list/3                                  12       1.355       0.071     

Logger.Utils.truncate_n/2                                           12       1.355       0.071     
Logger.Utils.truncate_n_list/3                                      77       0.000       0.794     
  Logger.Utils.truncate_n_list/3                                    89       1.355       0.865  <--
    :lists.reverse/1                                                12       0.151       0.102     
    Logger.Utils.truncate_n_list/3                                  77       0.000       0.794     
    Logger.Utils.truncate_n/2                                       77       0.000       0.339     

Tds.Protocol.msg_send/2                                              3       1.155       0.015     
  Tds.Messages.encode_msg/2                                          3       1.155       0.015  <--
    Tds.Messages.encode/2                                            3       1.140       0.052     

Tds.Messages.encode_msg/2                                            3       1.140       0.052     
  Tds.Messages.encode/2                                              3       1.140       0.052  <--
    Tds.Messages.encode_rpc/2                                        2       0.948       0.022     
    Tds.Messages.encode_packets/2                                    3       0.071       0.017     
    Tds.Encoding.UCS2.from_string/1                                  1       0.069       0.006     

Tds.Tokens.decode_column/1                                          24       1.048       0.613     
Tds.Tokens.decode_returnvalue/2                                      1       0.043       0.026     
  Tds.Types.decode_info/1                                           25       1.091       0.639  <--
    :lists.member/2                                                 75       0.333       0.333     
    Tds.Types.to_atom/1                                             25       0.100       0.100     
    :garbage_collect                                                 1       0.019       0.019     

Application.get_env/3                                               34       0.982       0.299     
  :application.get_env/3                                            34       0.982       0.299  <--
    :application.get_env/2                                          34       0.683       0.188     

Ecto.Repo.Queryable.execute/4                                        1       0.974       0.015     
  Ecto.Query.Planner.query/5                                         1       0.974       0.015  <--
    Ecto.Query.Planner.plan/3                                        1       0.909       0.036     
    Ecto.Query.Planner.query_with_cache/8                            1       0.046       0.015     
    Enum.unzip/1                                                     1       0.004       0.004     

Tds.Messages.encode/2                                                2       0.948       0.022     
  Tds.Messages.encode_rpc/2                                          2       0.948       0.022  <--
    Tds.Messages.encode_rpc_params/2                                 2       0.926       0.022     

Tds.Messages.encode_rpc/2                                            2       0.926       0.022     
Tds.Messages.encode_rpc_params/2                                     4       0.000       0.033     
  Tds.Messages.encode_rpc_params/2                                   6       0.926       0.055  <--
    Tds.Messages.encode_rpc_param/1                                  4       0.871       0.110     
    Tds.Messages.encode_rpc_params/2                                 4       0.000       0.033     

Ecto.Query.Planner.query/5                                           1       0.909       0.036     
  Ecto.Query.Planner.plan/3                                          1       0.909       0.036  <--
    Ecto.Query.Planner.plan_cache/3                                  1       0.730       0.013     
    Ecto.Query.Planner.plan_sources/2                                1       0.071       0.035     
    Ecto.Query.Planner.plan_wheres/2                                 1       0.032       0.013     
    Ecto.Query.Planner.plan_combinations/2                           1       0.019       0.009     
    Ecto.Query.Planner.plan_assocs/1                                 1       0.012       0.008     
    Ecto.Query.Planner.plan_select/2                                 1       0.005       0.005     
    Ecto.Query.Planner.plan_ctes/2                                   1       0.004       0.004     

Tds.Messages.encode_rpc_params/2                                     4       0.871       0.110     
  Tds.Messages.encode_rpc_param/1                                    4       0.871       0.110  <--
    Tds.Encoding.UCS2.from_string/1                                  4       0.291       0.023     
    Tds.Types.encode_data_type/1                                     4       0.274       0.022     
    Tds.Types.encode_data/3                                          4       0.181       0.032     
    Tds.Parameter.option_flags/1                                     4       0.015       0.015     

Kernel.inspect/1                                                     1       0.636       0.033     
Ecto.Adapters.SQL.log_iodata/7                                       1       0.183       0.029     
  Kernel.inspect/2                                                   2       0.819       0.062  <--
    Inspect.Algebra.to_doc/2                                         2       0.589       0.013     
    Inspect.Opts.new/1                                               2       0.097       0.023     
    Inspect.Algebra.format/2                                         2       0.047       0.011     
    Inspect.Algebra.group/1                                          2       0.016       0.010     
    :erlang.iolist_to_binary/1                                       2       0.008       0.008     

Ecto.Adapters.SQL.log_iodata/7                                       1       0.764       0.034     
  Ecto.Adapters.SQL.log_stacktrace/2                                 1       0.764       0.034  <--
    Exception.format_mfa/3                                           1       0.513       0.029     
    Ecto.Adapters.SQL.last_non_ecto/3                                1       0.096       0.005     
    IO.ANSI.light_black/0                                            1       0.047       0.010     
    IO.ANSI.reset/0                                                  1       0.045       0.008     
    Enum.reverse/1                                                   1       0.016       0.010     
    Ecto.Adapters.SQL.log_stacktrace_info/1                          1       0.013       0.008     

Tds.Protocol.msg_send/2                                              2       0.713       0.624     
Kernel.inspect/2                                                     2       0.008       0.008     
Inspect.BitString.inspect/2                                          1       0.007       0.007     
String.Chars.Tds.Query.to_string/1                                   1       0.005       0.005     
Enum.map_join/3                                                      1       0.004       0.004     
  :erlang.iolist_to_binary/1                                         7       0.737       0.648  <--
    :suspend                                                         1       0.062       0.000     
    :garbage_collect                                                 1       0.027       0.027     

Ecto.Query.Planner.plan/3                                            1       0.730       0.013     
  Ecto.Query.Planner.plan_cache/3                                    1       0.730       0.013  <--
    Ecto.Query.Planner.traverse_cache/4                              1       0.713       0.014     
    Enum.reverse/1                                                   1       0.004       0.004     

Ecto.Query.Planner.plan_cache/3                                      1       0.713       0.014     
  Ecto.Query.Planner.traverse_cache/4                                1       0.713       0.014  <--
    Ecto.Query.Planner.traverse_exprs/4                              1       0.649       0.005     
    Ecto.Query.Planner.finalize_cache/3                              1       0.050       0.029     

:application.get_env/3                                              34       0.683       0.188     
  :application.get_env/2                                            34       0.683       0.188  <--
    :application_controller.get_env/2                               34       0.495       0.301     

Tds.Protocol.handle_execute/4                                        1       0.681       0.012     
  Tds.Protocol.handle_close/3                                        1       0.681       0.012  <--
    Tds.Protocol.send_close/3                                        1       0.649       0.011     
    Access.get/2                                                     1       0.020       0.005     

Tds.Messages.encode_rpc_param/1                                      4       0.291       0.023     
Tds.Types.encode_string_type/1                                       2       0.164       0.012     
Tds.Types.encode_data/3                                              2       0.145       0.011     
Tds.Messages.encode/2                                                1       0.069       0.006     
  Tds.Encoding.UCS2.from_string/1                                    9       0.669       0.052  <--
    Tds.Utils.encode_chars/2                                         9       0.617       0.106     

Ecto.Adapters.SQL.log_iodata/7                                       1       0.652       0.011     
  Ecto.Adapters.SQL.log_ok_source/1                                  1       0.652       0.011  <--
    Kernel.inspect/1                                                 1       0.641       0.005     

Tds.Protocol.handle_close/3                                          1       0.649       0.011     
  Tds.Protocol.send_close/3                                          1       0.649       0.011  <--
    Tds.Protocol.msg_send/2                                          1       0.638       0.055     

Ecto.Query.Planner.traverse_cache/4                                  1       0.649       0.005     
  Ecto.Query.Planner.traverse_exprs/4                                1       0.649       0.005  <--
    Enum.reduce/3                                                    1       0.644       0.005     

Ecto.Adapters.SQL.log_ok_source/1                                    1       0.641       0.005     
  Kernel.inspect/1                                                   1       0.641       0.005  <--
    Kernel.inspect/2                                                 1       0.636       0.033     

Tds.Encoding.UCS2.from_string/1                                      9       0.617       0.106     
  Tds.Utils.encode_chars/2                                           9       0.617       0.106  <--
    Application.get_env/3                                            9       0.426       0.104     
    Excoding.encode/2                                                9       0.085       0.085     

Kernel.inspect/2                                                     2       0.589       0.013     
  Inspect.Algebra.to_doc/2                                           2       0.589       0.013  <--
    Inspect.inspect/2                                                2       0.576       0.023     

Tds.Protocol.msg_send/2                                              3       0.584       0.020     
  Tds.Protocol.setopts/2                                             3       0.584       0.020  <--
    :inet.setopts/2                                                  3       0.564       0.037     

Inspect.Algebra.to_doc/2                                             2       0.576       0.023     
  Inspect.inspect/2                                                  2       0.576       0.023  <--
    Inspect.BitString.inspect/2                                      1       0.501       0.023     
    Inspect.List.inspect/2                                           1       0.033       0.005     
    Inspect.impl_for!/1                                              2       0.019       0.010     

:inet_db.lookup_socket/1                                           116       0.573       0.498     
  :erlang.port_get_data/1                                          116       0.573       0.498  <--
    :garbage_collect                                                 3       0.075       0.075     

Tds.Protocol.setopts/2                                               3       0.564       0.037     
  :inet.setopts/2                                                    3       0.564       0.037  <--
    :prim_inet.setopts/2                                             3       0.487       0.048     
    :inet."-setopts/2-lc$^0/1-0-"/1                                  3       0.040       0.028     

Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.513       0.029     
  Exception.format_mfa/3                                             1       0.513       0.029  <--
    Macro.inspect_atom/2                                             2       0.446       0.027     
    Code.Identifier.extract_anonymous_fun_parent/1                   1       0.025       0.009     
    Exception.format_arity/1                                         1       0.013       0.009     

Enum."-reduce/3-lists^foldl/2-0-"/3                                 13       0.505       0.111     
  anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4             13       0.505       0.111  <--
    anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4           13       0.394       0.107     

Inspect.inspect/2                                                    1       0.501       0.023     
  Inspect.BitString.inspect/2                                        1       0.501       0.023  <--
    Code.Identifier.escape/3                                         1       0.272       0.006     
    String.printable?/2                                              1       0.171       0.005     
    Inspect.Algebra.color/3                                          1       0.028       0.010     
    :erlang.iolist_to_binary/1                                       1       0.007       0.007     

:application.get_env/2                                              34       0.495       0.301     
  :application_controller.get_env/2                                 34       0.495       0.301  <--
    :ets.lookup/2                                                   34       0.194       0.194     

:inet.setopts/2                                                      3       0.487       0.048     
  :prim_inet.setopts/2                                               3       0.487       0.048  <--
    :prim_inet.encode_opt_val/1                                      3       0.349       0.024     
    :prim_inet.ctl_cmd/3                                             3       0.090       0.029     

Tds.Protocol.msg_send/2                                              3       0.484       0.033     
  Enum.reduce_while/3                                                3       0.484       0.033  <--
    Enumerable.reduce/3                                              3       0.451       0.040     

DBConnection.run/6                                                   1       0.465       0.051     
  DBConnection.checkout/3                                            1       0.465       0.051  <--
    DBConnection.ConnectionPool.checkout/3                           1       0.360       0.009     
    Keyword.get/3                                                    2       0.025       0.016     
    Process.get/1                                                    1       0.009       0.005     
    DBConnection.past_event/3                                        2       0.009       0.009     
    :erlang.make_ref/0                                               1       0.006       0.006     
    :erlang.monotonic_time/0                                         1       0.005       0.005     

:prim_inet.async_recv/3                                            113       0.451       0.451     
  :prim_inet.enc_time/1                                            113       0.451       0.451  <--

Enum.reduce_while/3                                                  3       0.451       0.040     
  Enumerable.reduce/3                                                3       0.451       0.040  <--
    Enumerable.List.reduce/3                                         3       0.373       0.034     
    Enumerable.impl_for!/1                                           3       0.038       0.027     

Exception.format_mfa/3                                               2       0.446       0.027     
  Macro.inspect_atom/2                                               2       0.446       0.027  <--
    Macro.inner_classify/1                                           1       0.213       0.042     
    Macro.classify_atom/1                                            1       0.178       0.009     
    :erlang.atom_to_binary/1                                         2       0.028       0.020     

anonymous fn/2 in Tds.Messages.parse/3                               1       0.410       0.006     
  Tds.Messages.transform/2                                           1       0.410       0.006  <--
    Tds.Messages.transform/3                                         1       0.404       0.012     

Tds.Messages.transform/2                                             1       0.404       0.012     
Tds.Messages.transform/3                                            12       0.000       0.115     
  Tds.Messages.transform/3                                          13       0.404       0.127  <--
    Map.get/2                                                       12       0.261       0.083     
    Enum.reverse/1                                                   1       0.016       0.011     
    Tds.Messages.transform/3                                        12       0.000       0.115     

anonymous fn/3 in Ecto.Query.Planner.traverse_exprs/4               13       0.394       0.107     
  anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4             13       0.394       0.107  <--
    Ecto.Query.Planner.merge_cache/6                                13       0.287       0.143     

Macro.inspect_atom/2                                                 1       0.213       0.042     
Macro.classify_atom/1                                                1       0.169       0.044     
  Macro.inner_classify/1                                             2       0.382       0.086  <--
    String.Tokenizer.tokenize/1                                      2       0.170       0.021     
    Macro.operator?/2                                                4       0.053       0.035     
    :elixir_config.identifier_tokenizer/0                            2       0.038       0.021     
    :lists.member/2                                                  4       0.017       0.017     
    :erlang.atom_to_list/1                                           2       0.011       0.011     
    Macro.valid_alias?/1                                             2       0.007       0.007     

Enumerable.reduce/3                                                  3       0.373       0.034     
Enumerable.List.reduce/3                                             3       0.000       0.018     
  Enumerable.List.reduce/3                                           6       0.373       0.052  <--
    anonymous fn/4 in Tds.Protocol.msg_send/2                        3       0.321       0.034     
    Enumerable.List.reduce/3                                         3       0.000       0.018     

DBConnection.checkout/3                                              1       0.360       0.009     
  DBConnection.ConnectionPool.checkout/3                             1       0.360       0.009  <--
    DBConnection.Holder.checkout/3                                   1       0.351       0.025     

DBConnection.ConnectionPool.checkout/3                               1       0.351       0.025     
  DBConnection.Holder.checkout/3                                     1       0.351       0.025  <--
    DBConnection.Holder.checkout/5                                   1       0.236       0.011     
    DBConnection.Holder.abs_timeout/2                                1       0.053       0.015     
    System.monotonic_time/1                                          1       0.024       0.014     
    Keyword.get/3                                                    1       0.013       0.008     

:prim_inet.setopts/2                                                 3       0.349       0.024     
  :prim_inet.encode_opt_val/1                                        3       0.349       0.024  <--
    :prim_inet.enc_opt_val/2                                         3       0.325       0.018     

:prim_inet.encode_opt_val/1                                          3       0.325       0.018     
:prim_inet.enc_opt_val/4                                             3       0.000       0.012     
  :prim_inet.enc_opt_val/2                                           6       0.325       0.030  <--
    :prim_inet.enc_opt_val/4                                         3       0.307       0.079     

Enumerable.List.reduce/3                                             3       0.321       0.034     
  anonymous fn/4 in Tds.Protocol.msg_send/2                          3       0.321       0.034  <--
    :gen_tcp.send/2                                                  3       0.287       0.044     

:prim_inet.enc_opt_val/2                                             3       0.307       0.079     
  :prim_inet.enc_opt_val/4                                           3       0.307       0.079  <--
    :prim_inet.type_value/3                                          3       0.089       0.019     
    :prim_inet.enc_value/3                                           3       0.085       0.016     
    :prim_inet.type_opt/2                                            3       0.028       0.015     
    :prim_inet.enc_opt/1                                             3       0.014       0.014     
    :prim_inet.enc_opt_val/2                                         3       0.000       0.012     

anonymous fn/4 in Tds.Protocol.msg_send/2                            3       0.287       0.044     
  :gen_tcp.send/2                                                    3       0.287       0.044  <--
    :inet_tcp.send/2                                                 2       0.199       0.013     
    :inet_db.lookup_socket/1                                         3       0.044       0.028     

anonymous fn/6 in Ecto.Query.Planner.traverse_cache/4               13       0.287       0.143     
  Ecto.Query.Planner.merge_cache/6                                  13       0.287       0.143  <--
    Enum.map_reduce/3                                                6       0.054       0.030     
    Ecto.Query.Planner.cast_and_merge_params/5                       3       0.044       0.016     
    Ecto.Query.Planner.source_cache/2                                1       0.014       0.010     
    Ecto.Query.Planner.expr_to_cache/1                               2       0.012       0.012     
    Ecto.Query.Planner.merge_cache/3                                 3       0.011       0.011     
    Enum.reduce/3                                                    1       0.000       0.005     

Tds.Messages.encode_rpc_param/1                                      4       0.274       0.022     
  Tds.Types.encode_data_type/1                                       4       0.274       0.022  <--
    Tds.Types.encode_string_type/1                                   2       0.182       0.018     
    Tds.Types.encode_integer_type/1                                  2       0.070       0.032     

Inspect.BitString.inspect/2                                          1       0.272       0.006     
  Code.Identifier.escape/3                                           1       0.272       0.006  <--
    Code.Identifier.escape/4                                         1       0.266       0.005     

Tds.Messages.transform/3                                            12       0.261       0.083     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.009       0.006     
  Map.get/2                                                         13       0.270       0.089  <--
    :suspend                                                         1       0.128       0.000     
    Map.get/3                                                       13       0.053       0.053     

Ecto.Adapters.SQL.log_iodata/7                                       4       0.267       0.058     
  Ecto.Adapters.SQL.log_time/4                                       4       0.267       0.058  <--
    System.convert_time_unit/3                                       4       0.147       0.062     
    :io_lib_format.fwrite_g/1                                        4       0.062       0.036     

Code.Identifier.escape/3                                             1       0.266       0.005     
  Code.Identifier.escape/4                                           1       0.266       0.005  <--
    Code.Identifier.escape/5                                         1       0.261       0.019     

:application_controller.get_env/2                                   34       0.194       0.194     
:logger_config.get/2                                                 3       0.022       0.022     
Ecto.Query.Planner.query_lookup/6                                    1       0.016       0.016     
DBConnection.Holder.handle_or_cleanup/5                              2       0.013       0.013     
DBConnection.Holder.checkout_result/3                                1       0.009       0.009     
:telemetry_handler_table.list_for_event/1                            1       0.008       0.008     
  :ets.lookup/2                                                     42       0.262       0.262  <--

Code.Identifier.escape/4                                             1       0.261       0.019     
Code.Identifier.escape/5                                            11       0.000       0.153     
  Code.Identifier.escape/5                                          12       0.261       0.172  <--
    Code.Identifier.escape_map/1                                    11       0.045       0.045     
    Code.Identifier.escape_char/1                                   11       0.044       0.044     
    Code.Identifier.escape/5                                        11       0.000       0.153     

Keyword.get/2                                                        6       0.082       0.059     
Tds.Protocol.msg_send/2                                              3       0.043       0.026     
Tds.Protocol.handle_prepare/3                                        2       0.034       0.022     
Ecto.Adapters.SQL.log/4                                              2       0.026       0.017     
DBConnection.checkout/3                                              2       0.025       0.016     
Tds.Protocol.handle_execute/4                                        1       0.015       0.010     
DBConnection.Holder.checkout/3                                       1       0.013       0.008     
DBConnection.Holder.abs_timeout/2                                    1       0.013       0.009     
  Keyword.get/3                                                     18       0.251       0.167  <--
    :lists.keyfind/3                                                18       0.084       0.084     

DBConnection.Holder.checkout/3                                       1       0.236       0.011     
  DBConnection.Holder.checkout/5                                     1       0.236       0.011  <--
    DBConnection.Holder.checkout_call/5                              1       0.221       0.053     
    GenServer.whereis/1                                              1       0.004       0.004     

DBConnection.Holder.checkout/5                                       1       0.221       0.053     
  DBConnection.Holder.checkout_call/5                                1       0.221       0.053  <--
    :suspend                                                         1       0.080       0.000     
    DBConnection.Holder.start_deadline/5                             1       0.021       0.010     
    DBConnection.Holder.checkout_result/3                            1       0.021       0.012     
    :ets.update_element/3                                            1       0.016       0.016     
    :erlang.demonitor/2                                              1       0.013       0.013     
    :erlang.send/2                                                   1       0.011       0.011     
    :erlang.monitor/2                                                1       0.006       0.006     

:gen_tcp.send/2                                                      2       0.199       0.013     
  :inet_tcp.send/2                                                   2       0.199       0.013  <--
    :prim_inet.send/3                                                2       0.186       0.023     

Logger.Handler.log/2                                                 1       0.194       0.010     
  Logger.Utils.timestamp/2                                           1       0.194       0.010  <--
    :calendar.system_time_to_local_time/2                            1       0.184       0.015     

:inet_tcp.send/2                                                     2       0.186       0.023     
  :prim_inet.send/3                                                  2       0.186       0.023  <--
    :erlang.port_command/3                                           2       0.153       0.020     
    :prim_inet.send_recv_reply/2                                     2       0.010       0.010     

Logger.Utils.timestamp/2                                             1       0.184       0.015     
  :calendar.system_time_to_local_time/2                              1       0.184       0.015  <--
    :calendar.system_time_to_universal_time/2                        1       0.134       0.010     
    :erlang.universaltime_to_localtime/1                             1       0.035       0.035     

Tds.Types.encode_data_type/1                                         2       0.182       0.018     
  Tds.Types.encode_string_type/1                                     2       0.182       0.018  <--
    Tds.Encoding.UCS2.from_string/1                                  2       0.164       0.012     

Tds.Messages.encode_rpc_param/1                                      4       0.181       0.032     
  Tds.Types.encode_data/3                                            4       0.181       0.032  <--
    Tds.Encoding.UCS2.from_string/1                                  2       0.145       0.011     
    Tds.Types.int_type_size/1                                        1       0.004       0.004     

Logger.Utils.truncate_n_list/3                                      12       0.151       0.102     
String.Tokenizer.validate/2                                          2       0.027       0.018     
  :lists.reverse/1                                                  14       0.178       0.120  <--
    :lists.reverse/2                                                14       0.058       0.058     

Macro.inspect_atom/2                                                 1       0.178       0.009     
  Macro.classify_atom/1                                              1       0.178       0.009  <--
    Macro.inner_classify/1                                           1       0.169       0.044     

Tds.Utils.decode_chars/2                                            25       0.175       0.175     
  Excoding.decode/2                                                 25       0.175       0.175  <--

Inspect.BitString.inspect/2                                          1       0.171       0.005     
  String.printable?/2                                                1       0.171       0.005  <--
    String.recur_printable?/2                                        1       0.166       0.012     

Macro.inner_classify/1                                               2       0.170       0.021     
  String.Tokenizer.tokenize/1                                        2       0.170       0.021  <--
    String.Tokenizer.continue/6                                      2       0.105       0.011     
    String.Tokenizer.validate/2                                      2       0.044       0.017     

String.printable?/2                                                  1       0.166       0.012     
String.recur_printable?/2                                           11       0.000       0.108     
  String.recur_printable?/2                                         12       0.166       0.120  <--
    String.decrement/1                                              11       0.046       0.046     
    String.recur_printable?/2                                       11       0.000       0.108     

Application.get_env/3                                               34       0.160       0.160     
  Application.maybe_warn_on_app_env_key/2                           34       0.160       0.160  <--

Ecto.Adapters.SQL.log/4                                              3       0.055       0.016     
Tds.Protocol.handle_prepare/3                                        1       0.023       0.007     
DBConnection.Query.Tds.Query.decode/3                                1       0.023       0.009     
Tds.Protocol.handle_execute/4                                        1       0.020       0.005     
Tds.Protocol.handle_close/3                                          1       0.020       0.005     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.019       0.006     
  Access.get/2                                                       8       0.160       0.048  <--
    Access.get/3                                                     8       0.112       0.074     

:prim_inet.send/3                                                    2       0.153       0.020     
  :erlang.port_command/3                                             2       0.153       0.020  <--
    :erts_internal.port_command/3                                    2       0.133       0.133     

Ecto.Adapters.SQL.log_time/4                                         4       0.147       0.062     
  System.convert_time_unit/3                                         4       0.147       0.062  <--
    :erlang.convert_time_unit/3                                      4       0.054       0.038     
    System.normalize_time_unit/1                                     8       0.031       0.031     

SlowGoing.Repo.all/2                                                 1       0.147       0.031     
  Ecto.Repo.Supervisor.tuplet/2                                      1       0.147       0.031  <--
    Ecto.Repo.Registry.lookup/1                                      1       0.053       0.010     
    :erlang.process_info/2                                           1       0.022       0.022     
    Access.get/2                                                     1       0.019       0.006     
    Keyword.put/3                                                    1       0.013       0.009     
    Map.get/2                                                        1       0.009       0.006     

Ecto.Adapters.Tds.Connection.execute/4                               1       0.094       0.014     
Tds.Types.encode_integer_type/1                                      2       0.028       0.019     
Ecto.Repo.Supervisor.tuplet/2                                        1       0.013       0.009     
  Keyword.put/3                                                      4       0.135       0.042  <--
    Keyword.delete_key/2                                             1       0.076       0.006     
    :lists.keymember/3                                               4       0.017       0.017     

Keyword.get/3                                                       18       0.084       0.084     
Access.get/3                                                         8       0.038       0.038     
Keyword.put_new/3                                                    1       0.008       0.008     
Keyword.fetch/2                                                      1       0.004       0.004     
  :lists.keyfind/3                                                  28       0.134       0.134  <--

:calendar.system_time_to_local_time/2                                1       0.134       0.010     
  :calendar.system_time_to_universal_time/2                          1       0.134       0.010  <--
    :calendar.system_time_to_datetime/1                              1       0.119       0.005     
    :erlang.convert_time_unit/3                                      1       0.005       0.005     

:erlang.port_command/3                                               2       0.133       0.133     
  :erts_internal.port_command/3                                      2       0.133       0.133  <--

Tds.Tokens.decode_tokens/2                                           1       0.133       0.021     
  Tds.Tokens.decode_returnvalue/2                                    1       0.133       0.021  <--
    Tds.Encoding.UCS2.to_string/1                                    1       0.064       0.006     
    Tds.Types.decode_info/1                                          1       0.043       0.026     
    Tds.Types.decode_data/2                                          1       0.005       0.005     

:logger_backend.call_handlers/3                                      2       0.069       0.017     
:logger_backend.log_allowed/3                                        1       0.059       0.010     
  :logger_backend.apply_filters/4                                    3       0.128       0.027  <--
    :logger_backend.do_apply_filters/4                               3       0.101       0.025     

DBConnection.log/5                                                   1       0.125       0.008     
  DBConnection.LogEntry.new/5                                        1       0.125       0.008  <--
    DBConnection.LogEntry.parse_times/2                              1       0.117       0.015     

:calendar.system_time_to_universal_time/2                            1       0.119       0.005     
  :calendar.system_time_to_datetime/1                                1       0.119       0.005  <--
    :calendar.gregorian_seconds_to_datetime/1                        1       0.114       0.015     

DBConnection.LogEntry.new/5                                          1       0.117       0.015     
  DBConnection.LogEntry.parse_times/2                                1       0.117       0.015  <--
    Enum.reduce/3                                                    1       0.095       0.007     
    :erlang.monotonic_time/0                                         1       0.007       0.007     

:logger_backend.call_handlers/3                                      2       0.114       0.039     
  :logger_config.get/3                                               2       0.114       0.039  <--
    :logger_config.get/2                                             2       0.049       0.026     
    :persistent_term.get/2                                           2       0.010       0.010     
    :logger_config.table_key/1                                       2       0.008       0.008     
    :logger_config.less_or_equal_level/2                             2       0.008       0.008     

:calendar.system_time_to_datetime/1                                  1       0.114       0.015     
  :calendar.gregorian_seconds_to_datetime/1                          1       0.114       0.015  <--
    :calendar.gregorian_days_to_date/1                               1       0.095       0.014     
    :calendar.seconds_to_time/1                                      1       0.004       0.004     

Ecto.Adapters.SQL.log/4                                              1       0.040       0.013     
IO.ANSI.reset/0                                                      1       0.037       0.012     
IO.ANSI.light_black/0                                                1       0.037       0.010     
  String.Chars.to_string/1                                           3       0.114       0.035  <--
    String.Chars.impl_for!/1                                         3       0.037       0.024     
    String.Chars.Integer.to_string/1                                 2       0.028       0.019     
    String.Chars.Tds.Query.to_string/1                               1       0.014       0.009     

Ecto.Adapters.SQL.log/4                                              2       0.039       0.010     
Inspect.Algebra.color/3                                              2       0.037       0.010     
DBConnection.meter/1                                                 1       0.019       0.006     
DBConnection.Holder.abs_timeout/2                                    1       0.018       0.005     
  Keyword.get/2                                                      6       0.113       0.031  <--
    Keyword.get/3                                                    6       0.082       0.059     

Access.get/2                                                         8       0.112       0.074     
  Access.get/3                                                       8       0.112       0.074  <--
    :lists.keyfind/3                                                 8       0.038       0.038     

Logger.Handler.log/2                                                 1       0.109       0.025     
  Logger.Handler.erlang_metadata_to_elixir_metadata/1                1       0.109       0.025  <--
    Logger.Handler.form_fa/2                                         1       0.033       0.016     
    List.to_string/1                                                 1       0.025       0.009     
    :maps.to_list/1                                                  1       0.021       0.011     
    :maps.merge/2                                                    1       0.005       0.005     

String.Tokenizer.tokenize/1                                          2       0.105       0.011     
String.Tokenizer.continue/6                                         19       0.000       0.094     
  String.Tokenizer.continue/6                                       21       0.105       0.105  <--
    String.Tokenizer.continue/6                                     19       0.000       0.094     

:logger_backend.apply_filters/4                                      3       0.101       0.025     
:logger_backend.do_apply_filters/4                                   3       0.000       0.018     
  :logger_backend.do_apply_filters/4                                 6       0.101       0.043  <--
    :logger_filters.domain/2                                         1       0.033       0.011     
    Logger.Filter.process_level/2                                    1       0.021       0.010     
    Logger.Filter.silence_logger_exit/2                              1       0.004       0.004     
    :logger_backend.do_apply_filters/4                               3       0.000       0.018     

Tds.Types.decode_info/1                                             25       0.100       0.100     
  Tds.Types.to_atom/1                                               25       0.100       0.100  <--

Kernel.inspect/2                                                     2       0.097       0.023     
  Inspect.Opts.new/1                                                 2       0.097       0.023  <--
    Kernel.struct/2                                                  2       0.046       0.012     
    Inspect.Opts.default_inspect_fun/0                               2       0.028       0.018     

Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.096       0.005     
Ecto.Adapters.SQL.last_non_ecto/3                                   18       0.000       0.091     
  Ecto.Adapters.SQL.last_non_ecto/3                                 19       0.096       0.096  <--
    Ecto.Adapters.SQL.last_non_ecto/3                               18       0.000       0.091     

:calendar.gregorian_seconds_to_datetime/1                            1       0.095       0.014     
  :calendar.gregorian_days_to_date/1                                 1       0.095       0.014  <--
    :calendar.day_to_year/1                                          1       0.055       0.017     
    :calendar.year_day_to_date/2                                     1       0.026       0.012     

Tds.Protocol.decode/2                                                2       0.094       0.048     
  Tds.Protocol.message/3                                             2       0.094       0.048  <--
    Enum.find/3                                                      1       0.019       0.006     
    Tds.Protocol.mark_ready/1                                        2       0.009       0.009     
    List.first/1                                                     1       0.009       0.005     
    Process.get/2                                                    1       0.005       0.005     
    Map.get/3                                                        1       0.004       0.004     

:prim_inet.enc_opt_val/4                                             3       0.089       0.019     
  :prim_inet.type_value/3                                            3       0.089       0.019  <--
    :prim_inet.type_value_default/3                                  3       0.070       0.015     

:prim_inet.enc_opt_val/4                                             3       0.085       0.016     
  :prim_inet.enc_value/3                                             3       0.085       0.016  <--
    :prim_inet.enc_value_default/3                                   3       0.069       0.016     

Tds.Utils.encode_chars/2                                             9       0.085       0.085     
  Excoding.encode/2                                                  9       0.085       0.085  <--

:logger.log_allowed/4                                                1       0.080       0.005     
  :logger.add_default_metadata/1                                     1       0.080       0.005  <--
    :logger.add_default_metadata/2                                   1       0.075       0.012     

:logger_config.get/3                                                 2       0.049       0.026     
:logger.log_allowed/4                                                1       0.027       0.014     
  :logger_config.get/2                                               3       0.076       0.040  <--
    :ets.lookup/2                                                    3       0.022       0.022     
    :logger_config.table_key/1                                       3       0.014       0.014     

Keyword.put/3                                                        1       0.076       0.006     
Keyword.delete_key/2                                                 9       0.000       0.070     
  Keyword.delete_key/2                                              10       0.076       0.076  <--
    Keyword.delete_key/2                                             9       0.000       0.070     

:logger.add_default_metadata/1                                       1       0.075       0.012     
:logger.add_default_metadata/2                                       3       0.000       0.024     
  :logger.add_default_metadata/2                                     4       0.075       0.036  <--
    :logger.default/1                                                3       0.039       0.019     
    :logger.add_default_metadata/2                                   3       0.000       0.024     

Tds.Messages.encode/2                                                3       0.071       0.017     
  Tds.Messages.encode_packets/2                                      3       0.071       0.017  <--
    Tds.Messages.encode_packets/3                                    3       0.054       0.040     

Ecto.Query.Planner.plan/3                                            1       0.071       0.035     
  Ecto.Query.Planner.plan_sources/2                                  1       0.071       0.035  <--
    Ecto.Query.Planner.plan_from/2                                   1       0.011       0.005     
    Ecto.Query.Planner.plan_joins/4                                  1       0.009       0.006     
    Enum.reverse/1                                                   2       0.008       0.008     
    :erlang.list_to_tuple/1                                          1       0.004       0.004     
    :erlang.++/2                                                     1       0.004       0.004     

:prim_inet.type_value/3                                              3       0.070       0.015     
  :prim_inet.type_value_default/3                                    3       0.070       0.015  <--
    :prim_inet.type_value_1/3                                        3       0.055       0.017     

Tds.Types.encode_data_type/1                                         2       0.070       0.032     
  Tds.Types.encode_integer_type/1                                    2       0.070       0.032  <--
    Keyword.put/3                                                    2       0.028       0.019     
    Tds.Types.int_type_size/1                                        2       0.010       0.010     

:prim_inet.enc_value/3                                               3       0.069       0.016     
  :prim_inet.enc_value_default/3                                     3       0.069       0.016  <--
    :prim_inet.enc_value_1/3                                         3       0.053       0.015     

DBConnection.run/6                                                   1       0.069       0.006     
  DBConnection.checkin/1                                             1       0.069       0.006  <--
    DBConnection.Holder.checkin/1                                    1       0.063       0.011     

:logger_backend.call_handlers/3                                      1       0.068       0.005     
  :maps.without/2                                                    1       0.068       0.005  <--
    :lists.foldl/3                                                   1       0.063       0.012     

:maps.without/2                                                      1       0.063       0.012     
  :lists.foldl/3                                                     1       0.063       0.012  <--
    :lists.foldl_1/3                                                 1       0.047       0.009     
    :maps.remove/2                                                   1       0.004       0.004     

DBConnection.checkin/1                                               1       0.063       0.011     
  DBConnection.Holder.checkin/1                                      1       0.063       0.011  <--
    DBConnection.Holder.done/4                                       1       0.046       0.014     
    :erlang.monotonic_time/0                                         1       0.006       0.006     

Ecto.Adapters.SQL.log_time/4                                         4       0.062       0.036     
  :io_lib_format.fwrite_g/1                                          4       0.062       0.036  <--
    :erlang.float_to_list/2                                          4       0.026       0.026     

Tds.Protocol.handle_prepare/3                                        1       0.060       0.018     
  Tds.Parameter.prepared_params/1                                    1       0.060       0.018  <--
    Enum.map_join/3                                                  1       0.029       0.016     
    Tds.Parameter.name/2                                             1       0.009       0.005     
    List.wrap/1                                                      1       0.004       0.004     

System.convert_time_unit/3                                           4       0.054       0.038     
:calendar.system_time_to_universal_time/2                            1       0.005       0.005     
  :erlang.convert_time_unit/3                                        5       0.059       0.043  <--
    :erts_internal.time_unit/0                                       4       0.016       0.016     

Tds.Protocol.msg_send/2                                              3       0.059       0.018     
  Tds.Utils.use_elixir_calendar_types/1                              3       0.059       0.018  <--
    Process.put/2                                                    3       0.041       0.027     

Macro.inspect_atom/2                                                 2       0.028       0.020     
Code.Identifier.extract_anonymous_fun_parent/1                       1       0.016       0.010     
Logger.Handler.form_fa/2                                             1       0.013       0.009     
  :erlang.atom_to_binary/1                                           4       0.057       0.039  <--
    :erlang.atom_to_binary/2                                         4       0.018       0.018     

Tds.Utils.use_elixir_calendar_types/1                                3       0.041       0.027     
Tds.Protocol.handle_execute/4                                        1       0.016       0.011     
  Process.put/2                                                      4       0.057       0.038  <--
    :erlang.put/2                                                    4       0.019       0.019     

Map.get/2                                                           13       0.053       0.053     
Tds.Protocol.message/3                                               1       0.004       0.004     
  Map.get/3                                                         14       0.057       0.057  <--

Inspect.List.inspect/2                                               1       0.028       0.009     
Inspect.BitString.inspect/2                                          1       0.028       0.010     
  Inspect.Algebra.color/3                                            2       0.056       0.019  <--
    Keyword.get/2                                                    2       0.037       0.010     

:prim_inet.type_value_default/3                                      3       0.055       0.017     
  :prim_inet.type_value_1/3                                          3       0.055       0.017  <--
    :prim_inet.type_value_2/2                                        3       0.038       0.027     

:calendar.gregorian_days_to_date/1                                   1       0.055       0.017     
  :calendar.day_to_year/1                                            1       0.055       0.017  <--
    :calendar.dty/5                                                  1       0.028       0.015     
    :calendar.dy/1                                                   2       0.010       0.010     

Tds.Messages.encode_packets/2                                        3       0.054       0.040     
  Tds.Messages.encode_packets/3                                      3       0.054       0.040  <--
    Tds.Messages.encode_header/4                                     3       0.014       0.014     

:prim_inet.enc_value_default/3                                       3       0.053       0.015     
  :prim_inet.enc_value_1/3                                           3       0.053       0.015  <--
    :prim_inet.enc_value_2/2                                         3       0.038       0.025     

Macro.inner_classify/1                                               4       0.053       0.035     
  Macro.operator?/2                                                  4       0.053       0.035  <--
    Code.Identifier.unary_op/1                                       2       0.009       0.009     
    Code.Identifier.binary_op/1                                      2       0.009       0.009     

Ecto.Repo.Supervisor.tuplet/2                                        1       0.053       0.010     
Ecto.Repo.Registry.lookup/1                                          1       0.000       0.010     
  Ecto.Repo.Registry.lookup/1                                        2       0.053       0.020  <--
    GenServer.whereis/1                                              1       0.022       0.006     
    :ets.lookup_element/3                                            1       0.011       0.011     
    Ecto.Repo.Registry.lookup/1                                      1       0.000       0.010     

DBConnection.Query.describe/2                                        1       0.014       0.010     
DBConnection.Query.decode/3                                          1       0.014       0.010     
DBConnection.Query.encode/3                                          1       0.013       0.009     
DBConnection.Query.parse/2                                           1       0.012       0.008     
  DBConnection.Query.impl_for!/1                                     4       0.053       0.037  <--
    DBConnection.Query.impl_for/1                                    4       0.016       0.016     

DBConnection.Holder.checkout/3                                       1       0.053       0.015     
  DBConnection.Holder.abs_timeout/2                                  1       0.053       0.015  <--
    Keyword.get/2                                                    1       0.018       0.005     
    Keyword.get/3                                                    1       0.013       0.009     
    :erlang.min/2                                                    1       0.007       0.007     

Ecto.Query.Planner.traverse_cache/4                                  1       0.050       0.029     
  Ecto.Query.Planner.finalize_cache/3                                1       0.050       0.029  <--
    Ecto.Query.Planner.prepend_if/3                                  4       0.015       0.015     
    :maps.remove/2                                                   1       0.006       0.006     

DBConnection.prepare/4                                               1       0.021       0.011     
DBConnection.run_execute/5                                           1       0.014       0.008     
DBConnection.decode/4                                                1       0.014       0.008     
  DBConnection.event/2                                               3       0.049       0.027  <--
    :erlang.monotonic_time/0                                         3       0.022       0.022     

Ecto.Adapters.SQL.log/4                                              1       0.048       0.014     
  Logger.__should_log__/2                                            1       0.048       0.014  <--
    :logger.allow/2                                                  1       0.029       0.006     
    Logger.Handler.elixir_level_to_erlang_level/1                    1       0.005       0.005     

:lists.foldl/3                                                       1       0.047       0.009     
:lists.foldl_1/3                                                     3       0.000       0.025     
  :lists.foldl_1/3                                                   4       0.047       0.034  <--
    :maps.remove/2                                                   3       0.013       0.013     
    :lists.foldl_1/3                                                 3       0.000       0.025     

Kernel.inspect/2                                                     2       0.047       0.011     
  Inspect.Algebra.format/2                                           2       0.047       0.011  <--
    Inspect.Algebra.format/3                                         2       0.036       0.010     

Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.047       0.010     
  IO.ANSI.light_black/0                                              1       0.047       0.010  <--
    String.Chars.to_string/1                                         1       0.037       0.010     

String.recur_printable?/2                                           11       0.046       0.046     
  String.decrement/1                                                11       0.046       0.046  <--

Inspect.Opts.new/1                                                   2       0.046       0.012     
  Kernel.struct/2                                                    2       0.046       0.012  <--
    Kernel.struct/3                                                  2       0.034       0.010     

Ecto.Query.Planner.query/5                                           1       0.046       0.015     
  Ecto.Query.Planner.query_with_cache/8                              1       0.046       0.015  <--
    Ecto.Query.Planner.query_lookup/6                                1       0.026       0.010     
    Ecto.Query.Planner.build_meta/2                                  1       0.005       0.005     

DBConnection.Holder.checkin/1                                        1       0.046       0.014     
  DBConnection.Holder.done/4                                         1       0.046       0.014  <--
    DBConnection.Holder.cancel_deadline/1                            1       0.028       0.013     
    :ets.update_element/3                                            1       0.004       0.004     

Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.045       0.008     
  IO.ANSI.reset/0                                                    1       0.045       0.008  <--
    String.Chars.to_string/1                                         1       0.037       0.012     

Code.Identifier.escape/5                                            11       0.045       0.045     
  Code.Identifier.escape_map/1                                      11       0.045       0.045  <--

DBConnection.Holder.holder_apply/4                                   2       0.024       0.024     
DBConnection.Holder.checkout_call/5                                  1       0.016       0.016     
DBConnection.Holder.done/4                                           1       0.004       0.004     
  :ets.update_element/3                                              4       0.044       0.044  <--

String.Tokenizer.tokenize/1                                          2       0.044       0.017     
  String.Tokenizer.validate/2                                        2       0.044       0.017  <--
    :lists.reverse/1                                                 2       0.027       0.018     

Ecto.Query.Planner.merge_cache/6                                     3       0.044       0.016     
  Ecto.Query.Planner.cast_and_merge_params/5                         3       0.044       0.016  <--
    Enum.reduce/3                                                    3       0.000       0.015     

Code.Identifier.escape/5                                            11       0.044       0.044     
  Code.Identifier.escape_char/1                                     11       0.044       0.044  <--

Logger.Handler.log/2                                                 1       0.043       0.015     
  Logger.Handler.threshold/1                                         1       0.043       0.015  <--
    :counters.add/3                                                  1       0.015       0.011     
    :counters.get/2                                                  1       0.013       0.009     

Ecto.Adapters.SQL.log/4                                              1       0.041       0.005     
Ecto.Adapters.SQL.log_measurements/3                                 3       0.000       0.018     
  Ecto.Adapters.SQL.log_measurements/3                               4       0.041       0.023  <--
    Map.new/1                                                        1       0.018       0.012     
    Ecto.Adapters.SQL.log_measurements/3                             3       0.000       0.018     

Ecto.Adapters.SQL.log/4                                              1       0.040       0.013     
  :telemetry.execute/3                                               1       0.040       0.013  <--
    :telemetry_handler_table.list_for_event/1                        1       0.018       0.010     
    :lists.foreach/2                                                 1       0.009       0.005     

:inet.setopts/2                                                      3       0.040       0.028     
:inet."-setopts/2-lc$^0/1-0-"/1                                      3       0.000       0.012     
  :inet."-setopts/2-lc$^0/1-0-"/1                                    6       0.040       0.040  <--
    :inet."-setopts/2-lc$^0/1-0-"/1                                  3       0.000       0.012     

DBConnection.event/2                                                 3       0.022       0.022     
DBConnection.LogEntry.parse_times/2                                  1       0.007       0.007     
DBConnection.Holder.checkin/1                                        1       0.006       0.006     
DBConnection.checkout/3                                              1       0.005       0.005     
  :erlang.monotonic_time/0                                           6       0.040       0.040  <--

Enum."-reduce/3-lists^foldl/2-0-"/3                                  5       0.040       0.031     
  anonymous fn/2 in Tds.Messages.parse/3                             5       0.040       0.031  <--
    :erlang.setelement/3                                             1       0.005       0.005     
    List.wrap/1                                                      1       0.004       0.004     

:logger.add_default_metadata/2                                       3       0.039       0.019     
  :logger.default/1                                                  3       0.039       0.019  <--
    :logger.timestamp/0                                              1       0.016       0.010     
    :erlang.group_leader/0                                           1       0.004       0.004     

DBConnection.run_prepare/4                                           1       0.039       0.009     
  DBConnection.describe/4                                            1       0.039       0.009  <--
    DBConnection.Query.describe/2                                    1       0.030       0.011     

:prim_inet.type_value_1/3                                            3       0.038       0.027     
  :prim_inet.type_value_2/2                                          3       0.038       0.027  <--
    :prim_inet.enum_val/2                                            3       0.011       0.011     

:prim_inet.enc_value_1/3                                             3       0.038       0.025     
  :prim_inet.enc_value_2/2                                           3       0.038       0.025  <--
    :prim_inet.enum_val/2                                            3       0.013       0.013     

Macro.inner_classify/1                                               2       0.038       0.021     
  :elixir_config.identifier_tokenizer/0                              2       0.038       0.021  <--
    :persistent_term.get/2                                           2       0.009       0.009     
    :maps.get/3                                                      2       0.008       0.008     

Enumerable.reduce/3                                                  3       0.038       0.027     
  Enumerable.impl_for!/1                                             3       0.038       0.027  <--
    Enumerable.impl_for/1                                            3       0.011       0.011     

String.Chars.to_string/1                                             3       0.037       0.024     
  String.Chars.impl_for!/1                                           3       0.037       0.024  <--
    String.Chars.impl_for/1                                          3       0.013       0.013     

Inspect.Algebra.format/2                                             2       0.036       0.010     
Inspect.Algebra.format/3                                             4       0.000       0.026     
  Inspect.Algebra.format/3                                           6       0.036       0.036  <--
    Inspect.Algebra.format/3                                         4       0.000       0.026     

DBConnection.prepare_execute/4                                       1       0.036       0.008     
  DBConnection.parse/3                                               1       0.036       0.008  <--
    DBConnection.Query.parse/2                                       1       0.028       0.012     

DBConnection.run_prepare_execute/5                                   1       0.036       0.009     
  DBConnection.encode/5                                              1       0.036       0.009  <--
    DBConnection.Query.encode/3                                      1       0.027       0.010     

:logger_config.get/3                                                 2       0.010       0.010     
Inspect.Opts.default_inspect_fun/0                                   2       0.010       0.010     
:elixir_config.identifier_tokenizer/0                                2       0.009       0.009     
:logger_config.allow/2                                               1       0.006       0.006     
  :persistent_term.get/2                                             7       0.035       0.035  <--

:calendar.system_time_to_local_time/2                                1       0.035       0.035     
  :erlang.universaltime_to_localtime/1                               1       0.035       0.035  <--

System.convert_time_unit/3                                           8       0.031       0.031     
System.monotonic_time/1                                              1       0.004       0.004     
  System.normalize_time_unit/1                                       9       0.035       0.035  <--

Kernel.struct/2                                                      2       0.034       0.010     
  Kernel.struct/3                                                    2       0.034       0.010  <--
    Enum.reduce/3                                                    1       0.024       0.005     

:logger_backend.do_apply_filters/4                                   1       0.033       0.011     
  :logger_filters.domain/2                                           1       0.033       0.011  <--
    :logger_filters.filter_domain/4                                  1       0.018       0.006     
    :logger_filters.on_match/2                                       1       0.004       0.004     

Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.033       0.016     
  Logger.Handler.form_fa/2                                           1       0.033       0.016  <--
    :erlang.atom_to_binary/1                                         1       0.013       0.009     
    :erlang.integer_to_binary/1                                      1       0.004       0.004     

Inspect.inspect/2                                                    1       0.033       0.005     
  Inspect.List.inspect/2                                             1       0.033       0.005  <--
    Inspect.Algebra.color/3                                          1       0.028       0.009     

Logger.Handler.log/2                                                 1       0.032       0.007     
  Logger.Handler.notify/2                                            1       0.032       0.007  <--
    :gen_event.notify/2                                              1       0.025       0.006     

Ecto.Query.Planner.plan/3                                            1       0.032       0.013     
  Ecto.Query.Planner.plan_wheres/2                                   1       0.032       0.013  <--
    Enum.map/2                                                       2       0.019       0.011     

Enum."-reduce/3-lists^foldl/2-0-"/3                                  5       0.032       0.028     
  DBConnection.LogEntry.parse_time/2                                 5       0.032       0.028  <--
    :erlang.max/2                                                    1       0.004       0.004     

DBConnection.describe/4                                              1       0.030       0.011     
  DBConnection.Query.describe/2                                      1       0.030       0.011  <--
    DBConnection.Query.impl_for!/1                                   1       0.014       0.010     
    DBConnection.Query.Tds.Query.describe/2                          1       0.005       0.005     

Logger.__should_log__/2                                              1       0.029       0.006     
  :logger.allow/2                                                    1       0.029       0.006  <--
    :logger_config.allow/2                                           1       0.023       0.012     

Tds.Parameter.prepared_params/1                                      1       0.029       0.016     
  Enum.map_join/3                                                    1       0.029       0.016  <--
    Enum.map_intersperse/3                                           1       0.009       0.005     
    :erlang.iolist_to_binary/1                                       1       0.004       0.004     

:prim_inet.enc_opt_val/4                                             3       0.028       0.015     
  :prim_inet.type_opt/2                                              3       0.028       0.015  <--
    :prim_inet.type_opt_1/1                                          3       0.013       0.013     

:calendar.day_to_year/1                                              1       0.028       0.015     
  :calendar.dty/5                                                    1       0.028       0.015  <--
    :calendar.is_leap_year/1                                         1       0.009       0.005     
    :calendar.dy/1                                                   1       0.004       0.004     

String.Chars.to_string/1                                             2       0.028       0.019     
  String.Chars.Integer.to_string/1                                   2       0.028       0.019  <--
    :erlang.integer_to_binary/1                                      2       0.009       0.009     

Inspect.Opts.new/1                                                   2       0.028       0.018     
  Inspect.Opts.default_inspect_fun/0                                 2       0.028       0.018  <--
    :persistent_term.get/2                                           2       0.010       0.010     

DBConnection.parse/3                                                 1       0.028       0.012     
  DBConnection.Query.parse/2                                         1       0.028       0.012  <--
    DBConnection.Query.impl_for!/1                                   1       0.012       0.008     
    DBConnection.Query.Tds.Query.parse/2                             1       0.004       0.004     

DBConnection.Holder.done/4                                           1       0.028       0.013     
  DBConnection.Holder.cancel_deadline/1                              1       0.028       0.013  <--
    :erlang.cancel_timer/2                                           1       0.015       0.015     

Ecto.Repo.Queryable.all/3                                            1       0.027       0.011     
  Ecto.Queryable.to_query/1                                          1       0.027       0.011  <--
    Ecto.Queryable.impl_for!/1                                       1       0.012       0.008     
    Ecto.Queryable.Ecto.Query.to_query/1                             1       0.004       0.004     

DBConnection.encode/5                                                1       0.027       0.010     
  DBConnection.Query.encode/3                                        1       0.027       0.010  <--
    DBConnection.Query.impl_for!/1                                   1       0.013       0.009     
    DBConnection.Query.Tds.Query.encode/3                            1       0.004       0.004     

DBConnection.prepare_execute/4                                       1       0.027       0.008     
  DBConnection.meter/1                                               1       0.027       0.008  <--
    Keyword.get/2                                                    1       0.019       0.006     

:logger_backend.log_allowed/3                                        2       0.009       0.009     
:logger_backend.call_handlers/3                                      2       0.009       0.009     
:elixir_config.identifier_tokenizer/0                                2       0.008       0.008     
  :maps.get/3                                                        6       0.026       0.026  <--

:io_lib_format.fwrite_g/1                                            4       0.026       0.026     
  :erlang.float_to_list/2                                            4       0.026       0.026  <--

:calendar.gregorian_days_to_date/1                                   1       0.026       0.012     
  :calendar.year_day_to_date/2                                       1       0.026       0.012  <--
    :calendar.is_leap_year/1                                         1       0.009       0.005     
    :calendar.year_day_to_date2/2                                    1       0.005       0.005     

Ecto.Repo.Registry.lookup/1                                          1       0.022       0.006     
DBConnection.Holder.checkout/5                                       1       0.004       0.004     
  GenServer.whereis/1                                                2       0.026       0.010  <--
    Process.whereis/1                                                1       0.016       0.009     

Ecto.Query.Planner.query_with_cache/8                                1       0.026       0.010     
  Ecto.Query.Planner.query_lookup/6                                  1       0.026       0.010  <--
    :ets.lookup/2                                                    1       0.016       0.016     

Logger.Handler.notify/2                                              1       0.025       0.006     
  :gen_event.notify/2                                                1       0.025       0.006  <--
    :gen_event.send/2                                                1       0.019       0.019     

Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.025       0.009     
  List.to_string/1                                                   1       0.025       0.009  <--
    :unicode.characters_to_binary/1                                  1       0.016       0.010     

Exception.format_mfa/3                                               1       0.025       0.009     
  Code.Identifier.extract_anonymous_fun_parent/1                     1       0.025       0.009  <--
    :erlang.atom_to_binary/1                                         1       0.016       0.010     

:prim_inet.enc_value_2/2                                             3       0.013       0.013     
:prim_inet.type_value_2/2                                            3       0.011       0.011     
  :prim_inet.enum_val/2                                              6       0.024       0.024  <--

DBConnection.Holder.checkout/3                                       1       0.024       0.014     
  System.monotonic_time/1                                            1       0.024       0.014  <--
    :erlang.monotonic_time/1                                         1       0.006       0.006     
    System.normalize_time_unit/1                                     1       0.004       0.004     

SlowGoing.Repo.all/2                                                 1       0.006       0.006     
Tds.Protocol.message/3                                               1       0.005       0.005     
Logger.get_process_level/1                                           1       0.005       0.005     
Process.get/1                                                        1       0.004       0.004     
Ecto.Adapters.SQL.get_conn_or_pool/1                                 1       0.004       0.004     
  Process.get/2                                                      5       0.024       0.024  <--

:lists.foldl_1/3                                                     3       0.013       0.013     
Ecto.Query.Planner.finalize_cache/3                                  1       0.006       0.006     
:lists.foldl/3                                                       1       0.004       0.004     
  :maps.remove/2                                                     5       0.023       0.023  <--

:logger.allow/2                                                      1       0.023       0.012     
  :logger_config.allow/2                                             1       0.023       0.012  <--
    :persistent_term.get/2                                           1       0.006       0.006     
    :logger_config.less_or_equal_level/2                             1       0.005       0.005     

:logger_config.get/2                                                 3       0.014       0.014     
:logger_config.get/3                                                 2       0.008       0.008     
  :logger_config.table_key/1                                         5       0.022       0.022  <--

Ecto.Repo.Supervisor.tuplet/2                                        1       0.022       0.022     
  :erlang.process_info/2                                             1       0.022       0.022  <--

String.Chars.Integer.to_string/1                                     2       0.009       0.009     
Ecto.Adapters.SQL.log_stacktrace_info/1                              1       0.005       0.005     
Logger.Handler.form_fa/2                                             1       0.004       0.004     
Exception.format_arity/1                                             1       0.004       0.004     
  :erlang.integer_to_binary/1                                        5       0.022       0.022  <--

Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.021       0.011     
  :maps.to_list/1                                                    1       0.021       0.011  <--
    :erts_internal.map_next/3                                        1       0.006       0.006     
    :maps.to_list_internal/1                                         1       0.004       0.004     

DBConnection.Holder.handle_or_cleanup/5                              2       0.009       0.009     
Ecto.Adapters.SQL.sql_call/5                                         2       0.008       0.008     
Ecto.Query.Planner.plan_sources/2                                    1       0.004       0.004     
  :erlang.++/2                                                       5       0.021       0.021  <--

:logger_backend.do_apply_filters/4                                   1       0.021       0.010     
  Logger.Filter.process_level/2                                      1       0.021       0.010  <--
    Logger.get_process_level/1                                       1       0.011       0.006     

Ecto.Repo.Queryable.execute/4                                        1       0.021       0.009     
  Ecto.Query.Planner.attach_prefix/2                                 1       0.021       0.009  <--
    Keyword.fetch/2                                                  1       0.012       0.008     

DBConnection.Holder.checkout_call/5                                  1       0.021       0.010     
  DBConnection.Holder.start_deadline/5                               1       0.021       0.010  <--
    :erlang.start_timer/4                                            1       0.011       0.011     

DBConnection.Holder.checkout_call/5                                  1       0.021       0.012     
  DBConnection.Holder.checkout_result/3                              1       0.021       0.012  <--
    :ets.lookup/2                                                    1       0.009       0.009     

:logger.log_allowed/4                                                3       0.014       0.014     
Logger.Handler.erlang_metadata_to_elixir_metadata/1                  1       0.005       0.005     
  :maps.merge/2                                                      4       0.019       0.019  <--

:gen_event.notify/2                                                  1       0.019       0.019     
  :gen_event.send/2                                                  1       0.019       0.019  <--

Process.put/2                                                        4       0.019       0.019     
  :erlang.put/2                                                      4       0.019       0.019  <--

Inspect.inspect/2                                                    2       0.019       0.010     
  Inspect.impl_for!/1                                                2       0.019       0.010  <--
    Inspect.impl_for/1                                               2       0.009       0.009     

Tds.Protocol.message/3                                               1       0.019       0.006     
  Enum.find/3                                                        1       0.019       0.006  <--
    Enum.find_list/3                                                 1       0.013       0.009     

Ecto.Query.Planner.plan/3                                            1       0.019       0.009     
  Ecto.Query.Planner.plan_combinations/2                             1       0.019       0.009  <--
    Enum.map/2                                                       1       0.010       0.006     

:telemetry.execute/3                                                 1       0.018       0.010     
  :telemetry_handler_table.list_for_event/1                          1       0.018       0.010  <--
    :ets.lookup/2                                                    1       0.008       0.008     

:logger_filters.domain/2                                             1       0.018       0.006     
  :logger_filters.filter_domain/4                                    1       0.018       0.006  <--
    :logger_filters.is_prefix/3                                      1       0.012       0.008     

:logger.log_allowed/4                                                1       0.018       0.011     
  :logger.tid/0                                                      1       0.018       0.011  <--
    :ets.whereis/1                                                   1       0.007       0.007     

:erlang.atom_to_binary/1                                             4       0.018       0.018     
  :erlang.atom_to_binary/2                                           4       0.018       0.018  <--

:calendar.year_day_to_date/2                                         1       0.009       0.005     
:calendar.dty/5                                                      1       0.009       0.005     
  :calendar.is_leap_year/1                                           2       0.018       0.010  <--
    :calendar.is_leap_year1/1                                        2       0.008       0.008     

Ecto.Adapters.SQL.log_measurements/3                                 1       0.018       0.012     
  Map.new/1                                                          1       0.018       0.012  <--
    :maps.from_list/1                                                1       0.006       0.006     

Ecto.Adapters.Tds.Connection.execute/4                               1       0.018       0.009     
  Ecto.Adapters.Tds.Connection.prepare_params/1                      1       0.018       0.009  <--
    Enum.map_reduce/3                                                1       0.009       0.006     

Ecto.Adapters.SQL.sql_call/5                                         1       0.018       0.010     
  Ecto.Adapters.SQL.get_conn_or_pool/1                               1       0.018       0.010  <--
    Process.get/2                                                    1       0.004       0.004     
    Ecto.Adapters.SQL.key/1                                          1       0.004       0.004     

Keyword.put/3                                                        4       0.017       0.017     
  :lists.keymember/3                                                 4       0.017       0.017  <--

Ecto.Adapters.Tds.Connection.execute/4                               1       0.017       0.009     
  Keyword.put_new/3                                                  1       0.017       0.009  <--
    :lists.keyfind/3                                                 1       0.008       0.008     

List.to_string/1                                                     1       0.016       0.010     
  :unicode.characters_to_binary/1                                    1       0.016       0.010  <--
    :unicode.characters_to_binary/2                                  1       0.006       0.006     

:logger.default/1                                                    1       0.016       0.010     
  :logger.timestamp/0                                                1       0.016       0.010  <--
    :os.system_time/1                                                1       0.006       0.006     

:erlang.convert_time_unit/3                                          4       0.016       0.016     
  :erts_internal.time_unit/0                                         4       0.016       0.016  <--

GenServer.whereis/1                                                  1       0.016       0.009     
  Process.whereis/1                                                  1       0.016       0.009  <--
    :erlang.whereis/1                                                1       0.007       0.007     

Tds.Protocol.handle_execute/4                                        1       0.016       0.012     
  Process.delete/1                                                   1       0.016       0.012  <--
    :erlang.erase/1                                                  1       0.004       0.004     

Kernel.inspect/2                                                     2       0.016       0.010     
  Inspect.Algebra.group/1                                            2       0.016       0.010  <--
    Inspect.Algebra.group/2                                          2       0.006       0.006     

DBConnection.Query.impl_for!/1                                       4       0.016       0.016     
  DBConnection.Query.impl_for/1                                      4       0.016       0.016  <--

DBConnection.Holder.cancel_deadline/1                                1       0.015       0.015     
  :erlang.cancel_timer/2                                             1       0.015       0.015  <--

Logger.Handler.threshold/1                                           1       0.015       0.011     
  :counters.add/3                                                    1       0.015       0.011  <--
    :atomics.add/3                                                   1       0.004       0.004     

Tds.Messages.encode_rpc_param/1                                      4       0.015       0.015     
  Tds.Parameter.option_flags/1                                       4       0.015       0.015  <--

Ecto.Query.Planner.finalize_cache/3                                  4       0.015       0.015     
  Ecto.Query.Planner.prepend_if/3                                    4       0.015       0.015  <--

:prim_inet.enc_opt_val/4                                             3       0.014       0.014     
  :prim_inet.enc_opt/1                                               3       0.014       0.014  <--

:logger.log_allowed/4                                                1       0.014       0.009     
  :logger.proc_meta/0                                                1       0.014       0.009  <--
    :logger.get_process_metadata/0                                   1       0.005       0.005     

anonymous fn/2 in Tds.Messages.parse/3                               1       0.005       0.005     
anonymous fn/2 in Tds.Messages.parse/3                               1       0.005       0.005     
Tds.Messages.parse/3                                                 1       0.004       0.004     
  :erlang.setelement/3                                               3       0.014       0.014  <--

:calendar.day_to_year/1                                              2       0.010       0.010     
:calendar.dty/5                                                      1       0.004       0.004     
  :calendar.dy/1                                                     3       0.014       0.014  <--

Tds.Types.encode_integer_type/1                                      2       0.010       0.010     
Tds.Types.encode_data/3                                              1       0.004       0.004     
  Tds.Types.int_type_size/1                                          3       0.014       0.014  <--

Tds.Tokens.decode_tokens/2                                           1       0.014       0.010     
  Tds.Tokens.decode_doneproc/2                                       1       0.014       0.010  <--
    Tds.Tokens.decode_done/2                                         1       0.004       0.004     

Tds.Tokens.decode_tokens/2                                           1       0.014       0.008     
  Tds.Tokens.decode_doneinproc/2                                     1       0.014       0.008  <--
    Tds.Tokens.decode_done/2                                         1       0.006       0.006     

Tds.Tokens.decode_doneinproc/2                                       1       0.006       0.006     
Tds.Tokens.decode_tokens/2                                           1       0.004       0.004     
Tds.Tokens.decode_doneproc/2                                         1       0.004       0.004     
  Tds.Tokens.decode_done/2                                           3       0.014       0.014  <--

Tds.Messages.encode_packets/3                                        3       0.014       0.014     
  Tds.Messages.encode_header/4                                       3       0.014       0.014  <--

String.Chars.to_string/1                                             1       0.014       0.009     
  String.Chars.Tds.Query.to_string/1                                 1       0.014       0.009  <--
    :erlang.iolist_to_binary/1                                       1       0.005       0.005     

Ecto.Query.Planner.merge_cache/6                                     1       0.014       0.010     
  Ecto.Query.Planner.source_cache/2                                  1       0.014       0.010  <--
    SlowGoing.Platform.FloatsTest.__schema__/1                       1       0.004       0.004     

:prim_inet.type_opt/2                                                3       0.013       0.013     
  :prim_inet.type_opt_1/1                                            3       0.013       0.013  <--

:logger_config.get/3                                                 2       0.008       0.008     
:logger_config.allow/2                                               1       0.005       0.005     
  :logger_config.less_or_equal_level/2                               3       0.013       0.013  <--

DBConnection.Holder.checkout_call/5                                  1       0.013       0.013     
  :erlang.demonitor/2                                                1       0.013       0.013  <--

Logger.Handler.threshold/1                                           1       0.013       0.009     
  :counters.get/2                                                    1       0.013       0.009  <--
    :atomics.get/2                                                   1       0.004       0.004     

String.Chars.impl_for!/1                                             3       0.013       0.013     
  String.Chars.impl_for/1                                            3       0.013       0.013  <--

SlowGoing.Run.fetch_all/0                                            2       0.009       0.009     
Ecto.Query.Planner.source_cache/2                                    1       0.004       0.004     
  SlowGoing.Platform.FloatsTest.__schema__/1                         3       0.013       0.013  <--

Exception.format_mfa/3                                               1       0.013       0.009     
  Exception.format_arity/1                                           1       0.013       0.009  <--
    :erlang.integer_to_binary/1                                      1       0.004       0.004     

Enum.find/3                                                          1       0.013       0.009     
  Enum.find_list/3                                                   1       0.013       0.009  <--
    anonymous fn/1 in Tds.Protocol.message/3                         1       0.004       0.004     

Ecto.Adapters.SQL.log_stacktrace/2                                   1       0.013       0.008     
  Ecto.Adapters.SQL.log_stacktrace_info/1                            1       0.013       0.008  <--
    :erlang.integer_to_binary/1                                      1       0.005       0.005     

:logger_filters.filter_domain/4                                      1       0.012       0.008     
  :logger_filters.is_prefix/3                                        1       0.012       0.008  <--
    :lists.prefix/2                                                  1       0.004       0.004     

Ecto.Query.Planner.attach_prefix/2                                   1       0.012       0.008     
  Keyword.fetch/2                                                    1       0.012       0.008  <--
    :lists.keyfind/3                                                 1       0.004       0.004     

Ecto.Queryable.to_query/1                                            1       0.012       0.008     
  Ecto.Queryable.impl_for!/1                                         1       0.012       0.008  <--
    Ecto.Queryable.impl_for/1                                        1       0.004       0.004     

Ecto.Query.Planner.plan/3                                            1       0.012       0.008     
  Ecto.Query.Planner.plan_assocs/1                                   1       0.012       0.008  <--
    Ecto.Query.Planner.plan_assocs/3                                 1       0.004       0.004     

Ecto.Query.Planner.merge_cache/6                                     2       0.012       0.012     
  Ecto.Query.Planner.expr_to_cache/1                                 2       0.012       0.012  <--

Ecto.Repo.Registry.lookup/1                                          1       0.011       0.011     
  :ets.lookup_element/3                                              1       0.011       0.011  <--

DBConnection.Holder.start_deadline/5                                 1       0.011       0.011     
  :erlang.start_timer/4                                              1       0.011       0.011  <--

DBConnection.Holder.checkout_call/5                                  1       0.011       0.011     
  :erlang.send/2                                                     1       0.011       0.011  <--

Macro.inner_classify/1                                               2       0.011       0.011     
  :erlang.atom_to_list/1                                             2       0.011       0.011  <--

Logger.Filter.process_level/2                                        1       0.011       0.006     
  Logger.get_process_level/1                                         1       0.011       0.006  <--
    Process.get/2                                                    1       0.005       0.005     

Enumerable.impl_for!/1                                               3       0.011       0.011     
  Enumerable.impl_for/1                                              3       0.011       0.011  <--

Ecto.Query.Planner.plan_sources/2                                    1       0.011       0.005     
  Ecto.Query.Planner.plan_from/2                                     1       0.011       0.005  <--
    Ecto.Query.Planner.plan_source/3                                 1       0.006       0.006     

Ecto.Query.Planner.merge_cache/6                                     3       0.011       0.011     
  Ecto.Query.Planner.merge_cache/3                                   3       0.011       0.011  <--

:prim_inet.send/3                                                    2       0.010       0.010     
  :prim_inet.send_recv_reply/2                                       2       0.010       0.010  <--

SlowGoing.Repo.all/2                                                 1       0.010       0.006     
  SlowGoing.Repo.prepare_opts/2                                      1       0.010       0.006  <--
    SlowGoing.Repo.default_options/1                                 1       0.004       0.004     

:telemetry.execute/3                                                 1       0.009       0.005     
  :lists.foreach/2                                                   1       0.009       0.005  <--
    :lists.foreach_1/2                                               1       0.004       0.004     

Tds.Protocol.message/3                                               2       0.009       0.009     
  Tds.Protocol.mark_ready/1                                          2       0.009       0.009  <--

Tds.Parameter.prepared_params/1                                      1       0.009       0.005     
  Tds.Parameter.name/2                                               1       0.009       0.005  <--
    Tds.Parameter.do_name/3                                          1       0.004       0.004     

DBConnection.checkout/3                                              1       0.009       0.005     
  Process.get/1                                                      1       0.009       0.005  <--
    Process.get/2                                                    1       0.004       0.004     

Tds.Protocol.message/3                                               1       0.009       0.005     
  List.first/1                                                       1       0.009       0.005  <--
    List.first/2                                                     1       0.004       0.004     

Inspect.impl_for!/1                                                  2       0.009       0.009     
  Inspect.impl_for/1                                                 2       0.009       0.009  <--

Enum.map_join/3                                                      1       0.009       0.005     
  Enum.map_intersperse/3                                             1       0.009       0.005  <--
    Enum.map_intersperse_list/3                                      1       0.004       0.004     

Ecto.Query.Planner.plan_sources/2                                    1       0.009       0.006     
  Ecto.Query.Planner.plan_joins/4                                    1       0.009       0.006  <--
    Ecto.Query.Planner.plan_joins/8                                  1       0.003       0.003     

DBConnection.checkout/3                                              2       0.009       0.009     
  DBConnection.past_event/3                                          2       0.009       0.009  <--

Macro.operator?/2                                                    2       0.009       0.009     
  Code.Identifier.unary_op/1                                         2       0.009       0.009  <--

Macro.operator?/2                                                    2       0.009       0.009     
  Code.Identifier.binary_op/1                                        2       0.009       0.009  <--

:calendar.is_leap_year/1                                             2       0.008       0.008     
  :calendar.is_leap_year1/1                                          2       0.008       0.008  <--

Tds.Parameter.prepared_params/1                                      1       0.004       0.004     
anonymous fn/2 in Tds.Messages.parse/3                               1       0.004       0.004     
  List.wrap/1                                                        2       0.008       0.008  <--

:logger.tid/0                                                        1       0.007       0.007     
  :ets.whereis/1                                                     1       0.007       0.007  <--

Process.whereis/1                                                    1       0.007       0.007     
  :erlang.whereis/1                                                  1       0.007       0.007  <--

DBConnection.Holder.abs_timeout/2                                    1       0.007       0.007     
  :erlang.min/2                                                      1       0.007       0.007  <--

:erlang.port_control/3                                               1       0.007       0.007     
  :erlang.error/3                                                    1       0.007       0.007  <--

Macro.inner_classify/1                                               2       0.007       0.007     
  Macro.valid_alias?/1                                               2       0.007       0.007  <--

:unicode.characters_to_binary/1                                      1       0.006       0.006     
  :unicode.characters_to_binary/2                                    1       0.006       0.006  <--

:logger.timestamp/0                                                  1       0.006       0.006     
  :os.system_time/1                                                  1       0.006       0.006  <--

Map.new/1                                                            1       0.006       0.006     
  :maps.from_list/1                                                  1       0.006       0.006  <--

:maps.to_list/1                                                      1       0.006       0.006     
  :erts_internal.map_next/3                                          1       0.006       0.006  <--

System.monotonic_time/1                                              1       0.006       0.006     
  :erlang.monotonic_time/1                                           1       0.006       0.006  <--

DBConnection.Holder.checkout_call/5                                  1       0.006       0.006     
  :erlang.monitor/2                                                  1       0.006       0.006  <--

DBConnection.checkout/3                                              1       0.006       0.006     
  :erlang.make_ref/0                                                 1       0.006       0.006  <--

Inspect.Algebra.group/1                                              2       0.006       0.006     
  Inspect.Algebra.group/2                                            2       0.006       0.006  <--

Ecto.Query.Planner.plan_from/2                                       1       0.006       0.006     
  Ecto.Query.Planner.plan_source/3                                   1       0.006       0.006  <--

:logger.proc_meta/0                                                  1       0.005       0.005     
  :logger.get_process_metadata/0                                     1       0.005       0.005  <--

:calendar.year_day_to_date/2                                         1       0.005       0.005     
  :calendar.year_day_to_date2/2                                      1       0.005       0.005  <--

Tds.Tokens.decode_tokens/2                                           1       0.005       0.005     
  Tds.Tokens.decode_returnstatus/2                                   1       0.005       0.005  <--

Logger.__should_log__/2                                              1       0.005       0.005     
  Logger.Handler.elixir_level_to_erlang_level/1                      1       0.005       0.005  <--

Logger.Handler.log/2                                                 1       0.005       0.005     
  Logger.Handler.do_log/4                                            1       0.005       0.005  <--

Logger.__do_log__/4                                                  1       0.005       0.005     
  Logger.add_elixir_domain/1                                         1       0.005       0.005  <--

Enum."-reduce/3-lists^foldl/2-0-"/3                                  1       0.005       0.005     
  anonymous fn/2 in Kernel.struct/2                                  1       0.005       0.005  <--

Ecto.Repo.Queryable.execute/4                                        1       0.005       0.005     
  Ecto.Repo.Queryable.preprocessor/3                                 1       0.005       0.005  <--

Ecto.Repo.Queryable.execute/4                                        1       0.005       0.005     
  Ecto.Repo.Queryable.postprocessor/4                                1       0.005       0.005  <--

Ecto.Query.Planner.plan/3                                            1       0.005       0.005     
  Ecto.Query.Planner.plan_select/2                                   1       0.005       0.005  <--

Ecto.Query.Planner.query_with_cache/8                                1       0.005       0.005     
  Ecto.Query.Planner.build_meta/2                                    1       0.005       0.005  <--

Ecto.Adapters.SQL.log/4                                              1       0.005       0.005     
  Ecto.Adapters.SQL.sql_color/1                                      1       0.005       0.005  <--

Ecto.Adapters.SQL.log_iodata/7                                       1       0.005       0.005     
  Ecto.Adapters.SQL.log_ok_error/1                                   1       0.005       0.005  <--

DBConnection.Query.describe/2                                        1       0.005       0.005     
  DBConnection.Query.Tds.Query.describe/2                            1       0.005       0.005  <--

DBConnection.prepare/4                                               1       0.005       0.005     
  DBConnection.handle_common_result/3                                1       0.005       0.005  <--

DBConnection.log/5                                                   1       0.005       0.005     
  DBConnection.entry_result/1                                        1       0.005       0.005  <--

:maps.to_list/1                                                      1       0.004       0.004     
  :maps.to_list_internal/1                                           1       0.004       0.004  <--

:logger_filters.domain/2                                             1       0.004       0.004     
  :logger_filters.on_match/2                                         1       0.004       0.004  <--

:logger_filters.is_prefix/3                                          1       0.004       0.004     
  :lists.prefix/2                                                    1       0.004       0.004  <--

:lists.foreach/2                                                     1       0.004       0.004     
  :lists.foreach_1/2                                                 1       0.004       0.004  <--

DBConnection.LogEntry.parse_time/2                                   1       0.004       0.004     
  :erlang.max/2                                                      1       0.004       0.004  <--

Ecto.Query.Planner.plan_sources/2                                    1       0.004       0.004     
  :erlang.list_to_tuple/1                                            1       0.004       0.004  <--

:logger.default/1                                                    1       0.004       0.004     
  :erlang.group_leader/0                                             1       0.004       0.004  <--

Process.delete/1                                                     1       0.004       0.004     
  :erlang.erase/1                                                    1       0.004       0.004  <--

:calendar.gregorian_seconds_to_datetime/1                            1       0.004       0.004     
  :calendar.seconds_to_time/1                                        1       0.004       0.004  <--

:counters.get/2                                                      1       0.004       0.004     
  :atomics.get/2                                                     1       0.004       0.004  <--

:counters.add/3                                                      1       0.004       0.004     
  :atomics.add/3                                                     1       0.004       0.004  <--

Enum.find_list/3                                                     1       0.004       0.004     
  anonymous fn/1 in Tds.Protocol.message/3                           1       0.004       0.004  <--

Tds.Parameter.name/2                                                 1       0.004       0.004     
  Tds.Parameter.do_name/3                                            1       0.004       0.004  <--

Ecto.Repo.Queryable.execute/4                                        1       0.004       0.004     
  SlowGoing.Repo.prepare_query/3                                     1       0.004       0.004  <--

SlowGoing.Repo.prepare_opts/2                                        1       0.004       0.004     
  SlowGoing.Repo.default_options/1                                   1       0.004       0.004  <--

Logger.Handler.log/2                                                 1       0.004       0.004     
  Map.get_lazy/3                                                     1       0.004       0.004  <--

Logger.Handler.log/2                                                 1       0.004       0.004     
  Logger.Handler.erlang_level_to_elixir_level/1                      1       0.004       0.004  <--

:logger_backend.do_apply_filters/4                                   1       0.004       0.004     
  Logger.Filter.silence_logger_exit/2                                1       0.004       0.004  <--

List.first/1                                                         1       0.004       0.004     
  List.first/2                                                       1       0.004       0.004  <--

Ecto.Query.Planner.query/5                                           1       0.004       0.004     
  Enum.unzip/1                                                       1       0.004       0.004  <--

Enum.map_intersperse/3                                               1       0.004       0.004     
  Enum.map_intersperse_list/3                                        1       0.004       0.004  <--

Ecto.Queryable.to_query/1                                            1       0.004       0.004     
  Ecto.Queryable.Ecto.Query.to_query/1                               1       0.004       0.004  <--

Ecto.Queryable.impl_for!/1                                           1       0.004       0.004     
  Ecto.Queryable.impl_for/1                                          1       0.004       0.004  <--

Ecto.Query.Planner.plan/3                                            1       0.004       0.004     
  Ecto.Query.Planner.plan_ctes/2                                     1       0.004       0.004  <--

Ecto.Query.Planner.plan_assocs/1                                     1       0.004       0.004     
  Ecto.Query.Planner.plan_assocs/3                                   1       0.004       0.004  <--

Ecto.Repo.Queryable.all/3                                            1       0.004       0.004     
  Ecto.Query.Planner.ensure_select/2                                 1       0.004       0.004  <--

Ecto.Adapters.SQL.sql_call/5                                         1       0.004       0.004     
  Ecto.Adapters.SQL.with_log/3                                       1       0.004       0.004  <--

Ecto.Adapters.SQL.execute/6                                          1       0.004       0.004     
  Ecto.Adapters.SQL.put_source/2                                     1       0.004       0.004  <--

Ecto.Adapters.SQL.get_conn_or_pool/1                                 1       0.004       0.004     
  Ecto.Adapters.SQL.key/1                                            1       0.004       0.004  <--

DBConnection.Query.parse/2                                           1       0.004       0.004     
  DBConnection.Query.Tds.Query.parse/2                               1       0.004       0.004  <--

DBConnection.Query.encode/3                                          1       0.004       0.004     
  DBConnection.Query.Tds.Query.encode/3                              1       0.004       0.004  <--

DBConnection.Holder.holder_apply/4                                   1       0.004       0.004     
  DBConnection.Holder.augment_disconnect/1                           1       0.004       0.004  <--

DBConnection.log/5                                                   1       0.004       0.004     
  DBConnection.log_result/1                                          1       0.004       0.004  <--

Ecto.Query.Planner.plan_joins/4                                      1       0.003       0.003     
  Ecto.Query.Planner.plan_joins/8                                    1       0.003       0.003  <--

  :undefined                                                         0       0.000       0.000  <--
    :fprof.apply_start_stop/4                                        0   49403.551       0.024     
```

